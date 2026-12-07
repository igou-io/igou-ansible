# openshift-sno

Builds a single-node OpenShift cluster from scratch for each run, as one
KubeVirt VM on ocp's pod network, through the multicluster engine's assisted
installer. Expect about an hour for `create`.

## How it works

| Stage | What runs |
|---|---|
| create | Preflight (ocp, Casval, assisted-installer access). `openshift_assisted_sno` `infra` creates the pull secret, ClusterDeployment, AgentClusterInstall and InfraEnv and returns the discovery ISO URL. The provisioner's `create` boots the `sno` guest from that ISO behind a blank root disk and publishes NodePorts for SSH, `api` (6443) and `ingress` (443). `install` approves the Agent, waits for the installation and writes `kubeconfig` into the ephemeral directory, pointed at the `api` NodePort with `tls-server-name` set to the API name |
| prepare | Reads the node through that kubeconfig |
| converge | Deploys a small httpd fixture with an edge route |
| verify | Cluster version Available and settled, every cluster operator Available and not Degraded, one Ready control-plane node, and the route's page through the `ingress` NodePort with the route's Host header |
| destroy | The provisioner's `destroy` (VM, disks, Service), then the role's `destroy` (cluster resources, Agents, pull secret) |

The guest uses KubeVirt masquerade, so the node is always `10.0.2.2` and
the cluster is `api.sno.openshift.test`, the same for every run.
Runs are kept apart by the `sno-<run id>` resource names, so they can run in
parallel. Only the node's dnsmasq resolves the `.test` names, so the installer's
name-resolution validations are ignored; checks reach the API and ingress
through their NodePorts.

The host reaches SSH as `core` with the run's `identity_file` through its
management NodePort, for debugging. The scenario's own checks go through the
Kubernetes API.

## Prerequisites

- igou-openshift `components/multicluster-engine` (assisted-service) and the
  `ansible-molecule` RBAC for InfraEnvs, Agents, ClusterDeployments and
  AgentClusterInstalls in `molecule`, and to join the `default`
  ManagedClusterSet.
- The `img4.22.22-x86-64-appsub` ClusterImageSet, which MCE keeps current. Set
  `openshift_sno_image_set` for another release; the release needs an RHCOS
  image in `AgentServiceConfig` (4.21 and later by default).
- 1Password access for `redhat_pullsecret` in `lab_redhat`.
- A Casval lease, or `MOLECULE_STORAGE_PROFILE=truenas` for a regular worker
  with room for 8 vCPU and 24 GiB.

```bash
use ocp-ansible-molecule
molecule test -s openshift-sno
```

Other scenarios can reuse the pattern: `molecule create -s openshift-sno`
leaves a cluster whose kubeconfig is
`$MOLECULE_EPHEMERAL_DIRECTORY/kubeconfig`.
