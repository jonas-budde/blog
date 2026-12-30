---
date: 2026-12-30
showTableOfContents: true
draft: true
title: "How Fast Does AKS Node Auto-Repair Really Fix a Broken Node?"
description: "I broke the kubelet on AKS nodes and timed node auto-repair: detection, reboot, reimage and what the preview remediator-config changes. All numbers measured, OpenTofu with AVM included."
tags: ["Azure", "AKS", "Azure Kubernetes Service", "Node Auto-Repair", "Resilience", "AVM", "OpenTofu", "Terraform"]
type: "post"
---

![architecture](/media/node-auto-repair/architecture.png)

AKS node auto-repair is on by default on every cluster and most people never think about it until a node goes `NotReady` at night. It is not new: AKS introduced it in early 2020 as a ["passive feature"](https://github.com/Azure/AKS/issues/1003#issuecomment-597713769) that repairs nodes without any opt-in. Since 2025-02 AKS also emits [Kubernetes events](https://github.com/Azure/AKS/releases/tag/2025-02-20) for the repair actions.

The docs describe the sequence: a node that is `NotReady` is unhealthy and after five more minutes AKS reboots it, then reimages it, then redeploys it. They also say the whole process can take up to an hour. What they don't tell you is how long a single repair actually takes. So I measured it.

What is new: since November 2026 you can change the repair sequence yourself. The [docs](https://learn.microsoft.com/en-us/azure/aks/node-auto-repair#configure-node-auto-repair-preview) call it "configure node auto-repair (preview)". The page was updated on 2026-11-18, a release note does not exist. You create a `remediator-config` ConfigMap in `kube-system`, for example to drain the node first, to skip actions or to replace the node instead. I tested that too.

All code is in a repo you can reproduce: **[demo-node-auto-repair](https://github.com/jonas-budde/demo-node-auto-repair)**.

## The test setup

- AKS 1.36.6 in swedencentral, created with the [AVM module for managed clusters](https://registry.terraform.io/modules/Azure/avm-res-containerservice-managedcluster/azurerm) and OpenTofu
- A system pool with 1 node (never broken) and a `work` pool with 3 nodes
- A hardened app (podinfo, 3 replicas on separate nodes, PodDisruptionBudget) and a naive app (1 replica, no PDB)
- A prober on the system node that calls both apps once per second
- Fault injection with `az vmss run-command` on a work node, plus a script that records node state, prober output and Kubernetes events

The faults:

| Scenario | Fault |
|---|---|
| `stop` | `systemctl stop kubelet` |
| `disable` | `systemctl disable --now kubelet` |
| `persist` | systemd drop-in with `ExecStartPre=/bin/false`, survives a reboot |

## Results

With the default configuration a repair looked like this:

| Step | Time after the fault |
|---|---|
| Node `NotReady` | about 1 minute |
| First repair action (reboot) | 6 to 14 minutes |
| Reimage, if the reboot did not help | about 7 minutes after the reboot |
| Node `Ready` again, fault survives the reboot | 14 to 19 minutes |

What stands out:

- **The wait before the first action varies.** The node is `NotReady` after about a minute, but the first repair started between 6 and 14 minutes after the fault. Plan for that range, not for a fixed time.
- **A reboot takes about 100 seconds.** If the reboot fixes the fault, the node is back right after.
- **Escalation works as documented.** If the fault survives the reboot, AKS waits about 7 minutes and then reimages the node. The reimage takes about a minute.
- **A reboot undoes `systemctl disable`.** AKS starts the kubelet again on boot, so only the `persist` fault needed a reimage.

### Replicas decide whether users notice

- **The hardened app never failed a request** in any run. Kubernetes took the broken pod off the Service endpoints and the other replicas served the traffic.
- **The naive app was down for about 5 minutes every time.** That is not the repair time. It is the default toleration for `NotReady` nodes: after 5 minutes Kubernetes evicts the pod and starts it on a healthy node. The repair takes much longer and does not help a single replica at all.

### AKS remembers repair history per node

My first attempt ran all scenarios on the same node, one after another. A node that had been rebooted 15 minutes earlier went straight to a reimage and a later run skipped to redeploy. AKS keeps the repair state per node and continues the escalation instead of starting over. For clean results every run needs a fresh node.

### The preview `remediator-config`

I tested the configurations from the docs, for example drain and reimage only:

```yaml
data:
  appConfig: |
    {"cluster":{"nodeNotReady":{"enabled":true,"repair":{"cordonAndDrain":true,"reimage":true}}}}
```

Observed:

- **Drain and reimage:** the drain worked. AKS emitted `NodeCordonStart` and `NodeDrainStart` and the pods were evicted before the repair, which is the point of the feature. But AKS still rebooted first, although the docs say omitted actions are `false`. The reimage only followed after the reboot, as in the default sequence.
- **Delete with scale-up:** ignored. AKS ran the default sequence (reboot, reimage) and no replacement node came up.
- **Invalid JSON:** detected. AKS writes a `ConfigValidationFailed` event on the ConfigMap ("preexisting settings remain in effect"). Valid changes get `ConfigAccepted` or `ConfigDeleted`.
- **The drain can leave pods `Pending`.** With `topologySpreadConstraints` and `DoNotSchedule` over three nodes the drained node still counts as a topology domain, so the evicted pod had no valid place to go. Use `ScheduleAnyway` or spare nodes if drains should reschedule pods.

I reported the reboot despite the config and the ignored delete as [Azure/AKS#6183](https://github.com/Azure/AKS/issues/6183).

The VMSS activity log in the node resource group shows the repair operations (a restart and a reimage), initiated by the cluster identity:

![portal activity log](/media/node-auto-repair/portal-activity-log.png)

After the repairs all three nodes of the pool are `Ready` again:

![portal nodes](/media/node-auto-repair/portal-nodes.png)

## Alerting on repairs

The [2025-02 release notes](https://github.com/Azure/AKS/releases/tag/2025-02-20) say you can alert on the repair events like on other Kubernetes events. In Container Insights they are missing: the events use the newer events API (`reportingComponent: aks-auto-repair`) and the `KubeEvents` table does not get them. It only shows side effects such as `NodeNotReady` and `Rebooted`.

What works without any agent is the Activity Log of the node resource group. The repairs show up as "Restart Virtual Machine instance" and "Reimage Virtual Machine in a Virtual Machine Scale Set", started by the cluster identity. An Activity Log alert on reimage and redeploy fired in all my runs. It is in `infra/main.tf`, add an action group to get notified.

## What I'd take away

1. Auto-repair works, but the first action comes 6 to 14 minutes after the fault and a node with a persistent fault is back after 14 to 19 minutes. It is no substitute for replicas.
2. Replicas on separate nodes and a PDB keep users safe. Auto-repair brings your capacity back.
3. Watch for the `aks-auto-repair` events on nodes (`NodeRebootStart`, `NodeReimageStart`, `NodeRedeployStart`). Repeated repairs on the same node mean a real problem.
4. The `remediator-config` preview did not do what the docs say in two of three tests ([Azure/AKS#6183](https://github.com/Azure/AKS/issues/6183)). Check which actions it actually runs and watch the `Config*` events.
5. Alert on the repair itself with an Activity Log alert, see above. A reimaged node has a real problem.
