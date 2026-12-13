# 12. Deploy with Ankra

Chapters 3 and 8 install Samma with `helm install` and `kubectl create secret`. That works, but the
result is a cluster you changed by hand. [Ankra](https://ankra.io) manages a Kubernetes cluster and
its add-ons as stacks of Helm charts and manifests kept in Git, so an install is repeatable and the
cluster can be rebuilt from the repository.

This chapter shows how Samma fits that model, what exists today, and how to keep secrets out of Git.

## What you will learn

- Which Samma parts you can deploy through Ankra today, and which are still to come.
- How the Samma scanner is installed from an Ankra stack profile.
- How to give the SIEM its dashboard key without writing it into a values file.
- How to keep Secrets in Git encrypted with SOPS.

## What is available

| Part | With Ankra | State |
|---|---|---|
| Samma scanner (operator stack) | the `samma-scanner` stack profile | available |
| Samma SIEM on Kubernetes (`samma-siem` chart) | a `samma-siem` stack profile | **not yet**. It is planned (tracked as samma-4eq.2); until it ships, install the chart as in chapter 8 |
| Samma dashboard "Deploy with Ankra" button | applies the SIEM profile for you | **not yet**. The option in the dashboard is switched off until the profile and the Ankra API call exist |

This chapter does not describe commands for the parts marked "not yet". When they ship, this table
changes.

## 1. The scanner as a stack profile

A stack profile is a saved description of a stack: the charts, their versions and their values. You
apply it to a cluster that Ankra manages, instead of running `helm install` yourself. The
`samma-scanner` profile contains the operator stack from chapter 3, part 1: the operator, the target
API, NATS, TimescaleDB and the bridge.

1. Connect a cluster to Ankra (its own documentation covers that). Use **amd64** nodes, as in
   chapter 3.
2. Apply the `samma-scanner` stack profile to the cluster with the Ankra CLI or the Ankra
   dashboard. See the [Ankra documentation](https://docs.ankra.io) for the current command and
   options, which are not repeated here.
3. Check it as in chapter 3, step 1.2:

```sh
kubectl -n samma-io get pods
```

The TimescaleDB password and any other secret value must not be typed into the profile. Create
them as Secrets, as described in the last section.

The Samma dashboard (chapter 3, part 2) is a separate install. It is not part of the scanner profile.

## 2. The SIEM key as a Secret

Whichever way you install the SIEM, the dashboard connection needs the **SIEM key** from the
dashboard (SIEM, New SIEM, Connect a running SIEM). It is shown once.

Do not write it into your Helm values. Under GitOps the values file is committed, and a key in it is
a plaintext credential in Git. The `samma-siem` chart reads it from a Secret instead:

```sh
kubectl -n <namespace> create secret generic siem-dashboard-key \
  --from-literal=key=<the SIEM key>
```

```yaml
dashboard:
  enabled: true
  existingSecret: siem-dashboard-key
  secretKey: key
```

`secretKey` is the name of the entry inside the Secret and defaults to `key`. The dashboard's key
screen shows both snippets with your key filled in.

## 3. Secrets in Git with SOPS

If your cluster is deployed from Git, the Secret above has to live somewhere too. Do not commit it
as plain YAML. Encrypt it with [SOPS](https://github.com/getsops/sops) and commit the encrypted
file:

```sh
kubectl -n <namespace> create secret generic siem-dashboard-key \
  --from-literal=key=<the SIEM key> --dry-run=client -o yaml > siem-dashboard-key.yaml
sops --encrypt --in-place siem-dashboard-key.yaml   # needs a .sops.yaml with your age or KMS key
git add siem-dashboard-key.yaml
```

The cluster side must be able to decrypt it. How Ankra decrypts SOPS files in a stack is described
in the Ankra documentation. Keep the private key (age key or KMS access) out of the repository.

Apply the same rule to every credential in this guide: the TimescaleDB password, the dashboard's
`samma-app-secrets`, and the Postgres DSN of the SIEM. A Secret goes in as a Secret, encrypted, and
the chart refers to it by name.

## Checklist

- [ ] You know which parts are available through Ankra today (the scanner) and which are not (the SIEM profile).
- [ ] No Helm values file or stack definition in Git contains a key, password or token.
- [ ] `dashboard.existingSecret` names a Secret that exists in the SIEM's namespace.

## Next

Back to the [guide index](../README.md).
