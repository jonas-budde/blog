---
date: 2026-12-12
showTableOfContents: true
title: "AKS KMS Data Encryption in Practice"
description: "I switched AKS clusters between no KMS, platform-managed and customer-managed keys with OpenTofu and AzAPI, checked which roles the cluster really needs and looked at key rotation and a disabled key. All numbers measured."
tags: ["Azure", "AKS", "Azure Kubernetes Service", "KMS", "Key Vault", "Encryption", "AzAPI", "OpenTofu", "Terraform"]
type: "post"
---

![architecture](/media/kms-aks/architecture.png)

On 2026-10-25 the [AKS release notes](https://github.com/Azure/AKS/releases/tag/2026-10-25) announced that platform-managed keys for etcd encryption will be enabled by default for new clusters on Kubernetes 1.37 and later, unless infrastructure encryption is explicitly configured. So KMS data encryption is about to become the normal case. This post shows what it looks like in practice.

## Why KMS encryption?

Kubernetes secrets live in etcd. Azure encrypts the storage under it, but KMS encryption adds a layer in the cluster itself: the API server encrypts every secret with a data encryption key (DEK) before it is written to etcd, and the DEK is encrypted with a key encryption key (KEK) that stays outside of the cluster ([concepts](https://learn.microsoft.com/en-us/azure/aks/kms-data-encryption-concepts)). The stored data is then encrypted, even for someone who can read etcd.

AKS offers two variants:

- **No KMS:** secrets are only protected by the storage encryption of the platform.
- **Platform-managed key (PMK):** AKS manages the KEK and rotates it. You set one property and have nothing else to operate. This is the simplest way to get the extra layer. You enable it once and can check it with `az aks show --query securityProfile`. After that there is nothing to operate.
- **Customer-managed key (CMK):** the KEK is a key in your own Key Vault. You control rotation and access and you get an audit log of every key operation. That is what compliance rules usually ask for, but you also own the failure modes.

The [docs](https://learn.microsoft.com/en-us/azure/aks/kms-data-encryption) explain how to turn it on. They say less about the day 2 questions: Can I migrate without downtime? Which roles does the cluster really need? What happens to the key over time? So I tested it.

Everything is infrastructure as code with OpenTofu and [AzAPI](https://registry.terraform.io/providers/Azure/azapi/latest). If you want to test the deployment yourself, check out my demo repository: **[demo-kms-aks](https://github.com/jonas-budde/demo-kms-aks)**.

## The setup

- AKS 1.36.6, one system node, AKS API version `2026-07-01`, tested in swedencentral and germanywestcentral
- User-assigned identity, Log Analytics workspace and a Key Vault (Azure RBAC) with an RSA 2048 key
- The vault audit log goes to Log Analytics. This is my proof that the cluster really uses the key.
- A probe reads a secret from the API server every 2 seconds during every change

One variable, `kms_mode`, selects what the cluster gets:

| `kms_mode` | Security profile sent to the API |
|---|---|
| `none` | no KMS block |
| `pmk` | `kubernetesResourceObjectEncryptionProfile.infrastructureEncryption = Enabled` |
| `cmk-public` | the above plus `azureKeyVaultKms` with a versionless key ID and `keyVaultNetworkAccess = Public` |
| `cmk-private` | the same with `Private`, and the vault firewall on (`defaultAction = Deny`, bypass `AzureServices`) |

The schema embedded in the AzAPI provider did not know `2026-07-01` when I started, so I had to set `schema_validation_enabled = false` on the cluster resource. Newer provider versions (2.14.0) know it.

## Migrations without downtime

| Change | Duration | API probes |
|---|---|---|
| none to PMK | 3 min 49 s | 108 of 108 ok |
| PMK to CMK (public vault) | 2 min 05 s | 192 of 192 ok |
| CMK to PMK | 2 min 20 s | 103 of 103 ok |

Every change was a plain `tofu apply`. The API server stayed reachable and all secrets were intact afterwards.

### Gotcha: AzAPI does not see removed properties

For CMK to PMK my first attempt simply dropped `azureKeyVaultKms` from the body. `tofu apply` succeeded in 12 seconds and the cluster still had CMK enabled: there was no diff. The fix is to send the block explicitly:

```hcl
azureKeyVaultKms = { enabled = false }
```

In HCL, give both branches of a conditional the same object type and use `null` for unused attributes. Otherwise OpenTofu turns `enabled` into the string `"false"` and the API answers `UnmarshalError`.

## Proof that the key is used

With CMK the Key Vault audit log shows `KeyEncrypt` and `KeyDecrypt` calls from the identity of the cluster, with the key version that was current. With PMK there is nothing to see, because the vault belongs to the platform.

Diagnostics take several minutes to show up in Log Analytics. Creating new secrets does **not** produce new vault calls, because KMS v2 only calls the vault when the data encryption key is renewed or the key changes.

## Which roles does the cluster identity need?

This section and the next ones only apply to CMK. With PMK the vault belongs to the platform, so there are no roles, no vault and no key to look after.

The Learn pages disagree on the roles for the cluster identity:

| Source | Roles on the vault |
|---|---|
| Learn: [enable KMS data encryption](https://learn.microsoft.com/en-us/azure/aks/kms-data-encryption) | Key Vault Crypto User (encrypt and decrypt) and Key Vault Contributor (key management) |
| Learn: [migrate from legacy KMS](https://learn.microsoft.com/en-us/azure/aks/migrate-key-management-service-platform-managed-key-customer-managed-key) | Key Vault Crypto User and Key Vault Reader |
| What I found | Key Vault Crypto User and Key Vault Reader |

Without Reader, enabling CMK fails after 14 s with `AuthorizationFailed`: the identity is missing `Microsoft.KeyVault/vaults/read`. With Crypto User + Reader (and no Contributor) on a private vault I then went through the cluster life cycle:

- create the cluster with CMK (3 min 11 s, 217 of 217 probes ok)
- switch CMK off with `enabled = false`, and on again
- rotate the key and reconcile the cluster
- stop and start the cluster

None of these steps failed, and the audit log shows no `Forbidden` result for the cluster identity. After the restart the cluster decrypted with the old key version and encrypted with the new one, so the rotation was picked up without any extra role.

I reported the difference to the AKS docs team: [Azure/AKS#6159](https://github.com/Azure/AKS/issues/6159).

## Private vaults

The Learn setup for a "private" vault is a vault with public access enabled, `defaultAction = Deny` and the trusted services bypass. I tested a stricter variant: `publicNetworkAccess = Disabled`, `defaultAction = Deny`, bypass `AzureServices`. A cluster created with `keyVaultNetworkAccess = Private` works with it, and the audit log shows `KeyEncrypt` from the cluster identity. No private endpoint is involved.

If you run tofu from your laptop against such a vault, you need an IP rule for yourself for data plane calls (rotation) and the role Key Vault Crypto Officer.

## Disabling the key

I disabled the key of a running `cmk-private` cluster and then stopped and started it:

- A running cluster does not notice. The API server holds a cached data key, and secrets can still be read and written.
- A stop and start does notice: the start hangs in `Starting` and the audit log shows `KeyDecrypt` = `Forbidden` about every 30 seconds.
- After enabling the key again, the first `KeyDecrypt` worked within 4 seconds. The cluster needed about 8.5 more minutes to finish (31 min 30 s for the whole start). All secrets were intact.

So alert on the key state and on `Forbidden` results in the vault audit log. Otherwise you find out weeks later, during an upgrade or a restart.

## Key rotation

Rotation is a data plane operation (`az keyvault key rotate`), so it is a day 2 task and not part of the IaC. The ARM resource `Microsoft.KeyVault/vaults/keys` only creates the first version.

I rotated the key on a `cmk-public` cluster and polled the audit log every 5 minutes. After about 3 hours the cluster had still not used the new version. The Key Vault docs say services with versionless keys take "from one hour to 24 hours or more" to detect a new version, and AKS recommends waiting at least 7 days before deleting the old version. I stopped after about 3 hours, so I have no final number. A stop and start picks up the new version immediately: on a second cluster the first `KeyEncrypt` after the restart used the rotated version.

## IaC pitfalls with the key

- **The key cannot be destroyed through ARM.** `DELETE` returns `DeleteNotSupported`, so `tofu destroy` fails. Run `tofu state rm azapi_resource.key` first. The key goes away with the vault.
- **Drift cannot be reconciled.** If the key was disabled outside of the IaC, a PUT with `enabled = true` fails with `KeyCreationParametersDidNotMatchExistingKey`.
- **Role assignments need time.** A 60 second `time_sleep` before the cluster avoids a race.

## Azure Verified Modules

The [AVM managed cluster module](https://github.com/Azure/terraform-azurerm-avm-res-containerservice-managedcluster) did not support the PMK property yet (`kubernetesResourceObjectEncryptionProfile`), and its default API version rejected it. I opened a [pull request](https://github.com/Azure/terraform-azurerm-avm-res-containerservice-managedcluster/pull/378) for it. The change is merged into the `main` branch and waits for the next release, so it can be used from then on.

When you turn CMK off through the module, `azure_key_vault_kms = null` only omits the block and the cluster keeps CMK. Set `azure_key_vault_kms = { enabled = false }` instead.

## Takeaways

- Migrating between none, PMK and CMK is an in-place update without API downtime (all probes ok).
- Crypto User + Key Vault Reader was enough for the whole CMK life cycle in my tests. Contributor was not needed.
- A disabled key does not hurt a running cluster. It hurts the next stop/start or upgrade, so monitor it.
- With AzAPI, removing a property does not remove it in Azure. Send `enabled = false`.
- Rotation pickup takes longer than two hours, plan for that and do not delete old versions early.

All numbers are from single runs, treat them as examples.
