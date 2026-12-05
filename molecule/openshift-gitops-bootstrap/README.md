# openshift-gitops-bootstrap

Runs the production `playbooks/openshift/bootstrap_gitops.yaml` on a fresh
single-node cluster and checks that Argo CD takes over from there. The cluster
comes from the `openshift-sno` scenario's create, prepare and destroy
playbooks and inventory, unchanged. Expect about 45 minutes.

## How it works

| Stage | What runs |
|---|---|
| create, prepare, destroy | `openshift-sno`'s playbooks: a single-node cluster from MCE's assisted installer on one pod-network VM, and its kubeconfig in the ephemeral directory |
| converge | The bootstrap against the inventory host `molecule-sno` (`target_cluster` in `overrides.yml`), with that kubeconfig and dummy Connect seed values |
| verify | The GitOps operator installs; Argo CD is Available; `root-applications`, `metallb-operator` and `fixture` are Synced and Healthy; the fixture ConfigMap holds `molecule-sno` and `sno.10-0-2-2.nip.io`; the seeded Secrets hold the dummy values; the Argo CD UI answers through the `ingress` NodePort |

The root app syncs igou-openshift `clusters/molecule-sno` from `HEAD`, a test
root with only secret-free apps:

- `metallb-operator`, a shared component: an OLM install and an operator
  resource, Healthy only through the bootstrap's Subscription health check.
- `fixture`, a ConfigMap of `${CLUSTER_NAME}` and `${CLUSTER_BASE_DOMAIN}`
  that only the bootstrap's setenv plugin fills in.

It runs neither 1Password Connect nor External Secrets, so no 1Password
access reaches the test cluster. Changes to the test root must be on
igou-openshift's default branch before a run sees them.

## Prerequisites

The `openshift-sno` prerequisites (see `../openshift-sno/README.md`).

```bash
use ocp-ansible-molecule
molecule test -s openshift-gitops-bootstrap
```
