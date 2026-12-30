---
date: 2026-12-30
showTableOfContents: true
draft: true
title: "How Fast Does AKS Node Auto-Repair Really Fix a Broken Node?"
description: "I broke the kubelet on AKS nodes and timed node auto-repair: detection, reboot, reimage, and what the preview remediator-config changes. All numbers measured, OpenTofu with AVM included."
tags: ["Azure", "AKS", "Azure Kubernetes Service", "Node Auto-Repair", "Resilience", "AVM", "OpenTofu", "Terraform"]
type: "post"
---

![architecture](/media/node-auto-repair/architecture.png)

AKS node auto-repair is on by default on every cluster, and most people never think about it until a node goes `NotReady` at night. It is not new: AKS introduced it in early 2020 as a ["passive feature"](https://github.com/Azure/AKS/issues/1003#issuecomment-597713769) that repairs nodes without any opt-in, and the [documentation](https://learn.microsoft.com/en-us/azure/aks/node-auto-repair) was published on 2020-03-24. Customers could not even turn it off ([issue #2038](https://github.com/Azure/AKS/issues/2038)). Since 2025-02 AKS also emits [Kubernetes events](https://github.com/Azure/AKS/releases/tag/2025-02-20) for the repair actions.

The docs describe the sequence: a node that is `NotReady` is unhealthy, and after five more minutes AKS reboots it, then reimages it, then redeploys it. They also say the whole process can take up to an hour. What they don't give you is how long a single repair actually takes. So I measured it.

What is new is that you can now change the repair sequence yourself. The [docs](https://learn.microsoft.com/en-us/azure/aks/node-auto-repair#configure-node-auto-repair-preview) call it "configure node auto-repair (preview)": you create a `remediator-config` ConfigMap in `kube-system`, for example to drain the node first, to skip actions, or to replace the node instead. I could not find a release note with the date this preview started. I tested it too.

All code is in a repo you can reproduce: **[demo-node-auto-repair](https://github.com/jonas-budde/demo-node-auto-repair)**.

## The test setup

- AKS 1.36.6 in swedencentral, created with the [AVM module for managed clusters](https://registry.terraform.io/modules/Azure/avm-res-containerservice-managedcluster/azurerm) 0.9.0 and OpenTofu
- A system pool with 1 node (never broken) and a `work` pool with 3 nodes
- podinfo with 3 replicas, one per work node, a PodDisruptionBudget (`minAvailable: 2`)
- A prober on the system node that requests the podinfo Service once per second
- Fault injection with `az vmss run-command` on one work node, and a script that records node state every 5 seconds, the prober output and the Kubernetes events

The faults:

| Scenario | Fault |
|---|---|
| `stop` | `systemctl stop kubelet` |
| `disable` | `systemctl disable --now kubelet` |
| `persist` | systemd drop-in with `ExecStartPre=/bin/false`, survives a reboot |

Every scenario ran on its own untouched node, for a reason described below.

## Results

Times are seconds after the fault. Every scenario ran once, so treat them as examples, not as a distribution.

A second series (below) used the `persist` fault, five default runs and the other configurations, and ran two apps at the same time: the hardened one and a naive one with a single replica and no PDB.

| Run | NotReady | First repair action | Node Ready again | Failed probe requests |
|---|---|---|---|---|
| `stop`, defaults | 68 s | reboot at 861 s | 951 s | 0 of 2392 |
| `disable`, defaults | 68 s | reboot at 377 s | 479 s | 0 of 1352 |
| `persist`, defaults | 68 s | reboot at 367 s, reimage at 771 s | 829 s | 0 of 921 |
| `disable`, drain and reimage config | 74 s | drain at 575 s, reboot at 577 s | 687 s | 0 of 778 |

What stands out:

- **Detection is not a fixed number.** The node controller marks the node `NotReady` after about a minute, but the first repair action started 6 to 14 minutes after the fault in my runs. The same fault (`stop` vs `disable`) gave 861 s and 377 s. Plan for "somewhere between 6 and 14 minutes", not for a fixed time.
- **A reboot takes about 100 seconds** from `NodeRebootStart` to the node being Ready (90 to 100 s in all runs).
- **Escalation works as documented.** With a fault that survives a reboot, AKS rebooted at 367 s, waited about 5 minutes (reboot ended at 469 s, reimage started at 771 s), reimaged, and the node was Ready at 829 s. The reimage itself took about 60 seconds.
- **Users did not notice.** The prober saw no failed request in any run. Kubernetes took the pods off the Service endpoints within about a minute, and the other two replicas served the traffic. This only holds because there were replicas elsewhere: with one replica you would have a full outage for the whole repair.

`disable` did not need a reimage, even though I expected it to. AKS starts the kubelet again on boot, so a reboot undoes `systemctl disable`. That is why the `persist` scenario exists.

### Second series: repeats, configs, and hardened versus naive

For each round I recycled the work pool (fresh nodes) and broke two nodes at the same time with the `persist` fault: one node without and one with the single-replica app. The default configuration ran five times, so 10 repairs (times in seconds after the fault):

| Default config, 10 repairs | Min | Max |
|---|---|---|
| Node `NotReady` | 64 s | 96 s |
| First repair action (reboot) | 439 s | 650 s |
| Reimage starts | 843 s | 1053 s |
| Node Ready again | 903 s | 1117 s |

The reboot-to-reimage gap was 403 to 404 s in all 10 runs, the reboot itself about 100 s and the reimage about 60 s. Only the wait before the first action varies, by about 3.5 minutes.

The other configs, two rounds each (the invalid config one round):

| Config | First actions (s after fault) | Node Ready | Hardened app | Naive app |
|---|---|---|---|---|
| drain and reimage | cordon and drain 372, reboot 375, reimage 779 | 845 s | 0 failed | 299 of 940 failed |
| delete with scale-up | reboot 416, reimage 819 | 877 s | 0 failed | 299 of 517 failed |
| invalid JSON after a valid config | reboot 492, reimage 897 | 965 s | 0 failed | not tested |

- **The hardened app never failed a request** in any of the 14 runs (3 replicas, PDB). The naive app (1 replica, no PDB) had an outage of about 300 s every time (298 to 310 s in the runs with a complete probe log).
- **The 300 s is not the repair time.** It is the default 5 minute toleration for `NotReady` nodes: after that Kubernetes evicts the pod and the replacement starts on a healthy node. Without replicas, the pod is gone for that long, and the node repair, which takes 15 minutes, does not help you at all.
- **The drain-and-reimage config still rebooted first**, in both rounds, also with a fault that a reboot cannot fix. The docs say omitted actions are `false`. The drain happened, but the reboot was not skipped.
- **The delete-with-scale-up config did not delete anything**, in both rounds. The sequence was the default one (reboot, reimage) and no replacement node came up. I used the format from the docs and could not find out why it was ignored, so I would not rely on this action in the preview yet.
- **An invalid config is detected.** AKS writes a `ConfigValidationFailed` event ("preexisting settings remain in effect") on the ConfigMap, and `ConfigAccepted` / `ConfigDeleted` for valid changes. In my run the node was then repaired with the default sequence, without a drain. See `docs/evidence/config-events.txt`.

### AKS remembers repair history per node

My first attempt ran all scenarios on the same node, one after another. The results looked wrong: a node that had been rebooted 15 minutes earlier went straight to a reimage after about 2 minutes, and a later run skipped to redeploy. AKS keeps the repair state per node and continues the escalation instead of starting over. I threw those runs away and rebuilt the cluster so that every scenario has a fresh node. If you test this yourself, do the same.

### The preview `remediator-config`

I applied the example from the docs: `cordonAndDrain: true` and `reimage: true` (the omitted actions are `false` by the docs).

```yaml
data:
  appConfig: |
    {"cluster":{"nodeNotReady":{"enabled":true,"repair":{"cordonAndDrain":true,"reimage":true}}}}
```

Observed:

- The config was picked up: AKS emitted `NodeCordonStart`, `NodeDrainStart` and `Evicted` events at 575 s, and the pods on the node were evicted before the repair, which is the point of the feature.
- It **rebooted** the node (`NodeRebootStart` at 577 s) instead of reimaging only. According to the docs, `reboot` should be `false` when you configure any other action. In this run the node came back after the reboot, so no reimage was needed, and I can't tell whether the reimage would have followed. This is a preview, so I would check this on your own cluster before relying on it.
- The drain left one replica `Pending` for the rest of the repair. My Deployment uses `topologySpreadConstraints` with `DoNotSchedule` over three nodes, and the drained node still counts as a topology domain, so the evicted pod had no valid place to go. Use `ScheduleAnyway` or enough spare nodes if you want drains to reschedule pods.

The VMSS activity log in the node resource group shows the repair operations (a restart and a reimage), initiated by the cluster identity:

![portal activity log](/media/node-auto-repair/portal-activity-log.png)

After the repairs all three nodes of the pool are `Ready` again:

![portal nodes](/media/node-auto-repair/portal-nodes.png)

## Alerting on repairs

The [2025-02 release notes](https://github.com/Azure/AKS/releases/tag/2025-02-20) say you can ingest the repair events and alert on them like other Kubernetes events, so I expected to find them in Container Insights, in the `KubeEvents` table. They were not there. The AKS auto-repair events use the newer events API (`reportingComponent: aks-auto-repair`, no `source.component`), and Container Insights does not collect them. What `KubeEvents` does contain is the side effects: `NodeNotReady`, `KubeletIsDown`, `Rebooted`. (Also note that the OMS agent with Azure AD auth ingests nothing without a data collection rule, and the AVM module does not create one. `infra/main.tf` has the rule and the association.)

The operations are visible in the Activity Log of the node resource group, started by the cluster identity: "Restart Virtual Machine instance" and "Reimage Virtual Machine in a Virtual Machine Scale Set". An Activity Log alert on the reimage and redeploy operations works without any agent. It is in `infra/main.tf` and fired for every repair in my runs (`docs/evidence/alerts-fired.txt`). Add an action group to get notified.

## What I'd take away

1. Auto-repair works, but it takes 6 to 14 minutes before the first action. A fault that a reboot fixes is over about 100 seconds later, a persistent one takes 15 to 19 minutes until the node is Ready again. It is not a substitute for replicas.
2. Replicas on separate nodes and a PDB are what keep users safe. Auto-repair is what brings your capacity back.
3. Watch for the `aks-auto-repair` events on nodes (`NodeRebootStart`, `NodeReimageStart`, `NodeRedeployStart`). They are the only signal that repairs happen, and repeated repairs on the same node mean a real problem.
4. The `remediator-config` preview did not do what the docs say in two of three tests (reboot despite reimage-only, no delete). Verify the action sequence it actually runs, and watch the `Config*` events.
5. Alert on the repair itself, see below. A node that is reimaged is a node that has a real problem.

## Reproduce

```bash
cd infra && tofu init && tofu apply -var-file=../my.tfvars && cd ..
kubectl apply -f manifests/app.yaml
scripts/run.sh persist default 0
uv run scripts/analyze.py results/persist-default0
```

The raw timelines are in `docs/evidence/`. Delete the resource group with `az group delete` when you are done: a PDB with `minAvailable: 2` blocks `tofu destroy` on the node pool, because the drain can never finish.

## Caveats

- The first series has one run per scenario, the second five default runs and two per other config (one for the invalid config), one region (swedencentral), AKS 1.36.6, Ubuntu 24.04 nodes.
- The fault is a stopped or broken kubelet. Other `NotReady` causes (network, disk, VM issues) may behave differently.
- Probe logs of some naive runs were cut short when a `kubectl logs` stream dropped. Only runs with a complete log are used for the outage durations.
- Why the delete-with-scale-up config was ignored is open.
- In the first series the `persist` run reused node 0, which the `stop` run had repaired (reboot) about an hour earlier, because the region had no spare vCPU quota for a fourth node. Its first reboot came at 367 s, so old repair history did not obviously matter, but it is not a perfectly clean node.
