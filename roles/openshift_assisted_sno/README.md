# openshift_assisted_sno

Builds a disposable single-node OpenShift cluster through the multicluster
engine's assisted installer (`InfraEnv`, `ClusterDeployment`,
`AgentClusterInstall`) on an OpenShift hub, for a KubeVirt VM that boots the
discovery ISO on the pod network.

The role does not create the VM. The caller boots one from the ISO URL between
the `infra` and `install` entry points, so a Molecule provisioner or another
role can own its lifecycle.

## Requirements

- MCE with assisted-service enabled on the hub (igou-openshift
  `components/multicluster-engine`), and a current `ClusterImageSet`.
- `kubernetes.core` and access to InfraEnvs, Agents, ClusterDeployments and
  AgentClusterInstalls in the target namespace, plus `create` on
  `managedclustersets/join` for `openshift_assisted_sno_cluster_set`
  (`default`): MCE's admission webhook checks it for every new
  ClusterDeployment.
- A VM in that namespace with a masquerade pod-network interface, a blank root
  disk first in the boot order and the ISO as a CD-ROM. Masquerade gives the
  node the fixed address `10.0.2.2`, which the default machine network relies
  on.

## Entry points

| Entry point | Does |
|---|---|
| `infra` | Creates the pull-secret Secret, ClusterDeployment, AgentClusterInstall and InfraEnv; sets `openshift_assisted_sno_iso_url` (contains a token) |
| `install` | Approves the Agent, waits for the installation and writes the admin kubeconfig with its server set to `openshift_assisted_sno_api_endpoint` and `tls-server-name` set to the API name |
| `destroy` | Deletes those resources and the run's Agents, and hive's `hive-trusted-cabundle` ConfigMap once no ClusterDeployment is left in the namespace; safe to repeat |

See `meta/argument_specs.yml` for every variable. The defaults:

| Variable | Default |
|---|---|
| `openshift_assisted_sno_cluster_name` | `sno` |
| `openshift_assisted_sno_base_domain` | `openshift.test` |
| `openshift_assisted_sno_machine_network` | `10.0.2.0/24` |
| `openshift_assisted_sno_cluster_network` | `10.136.0.0/14` (host prefix 23) |
| `openshift_assisted_sno_service_network` | `172.31.0.0/16` |
| `openshift_assisted_sno_ignored_host_validations` | `api-domain-name-resolved-correctly`, `api-int-domain-name-resolved-correctly`, `apps-domain-name-resolved-correctly` |

The cluster and service networks avoid ocp's own `10.128.0.0/14` and
`172.30.0.0/16`, so the guest can still reach the hub's DNS.

Nothing outside the cluster resolves its names: callers reach the API and
ingress through published ports, with `tls-server-name` or a `Host` header.
Inside, the node's dnsmasq answers `api`, `api-int` and `*.apps` and puts the
cluster domain first in every pod's DNS search list. A base domain that
resolves other names breaks pods' external lookups: with nip.io, `github.com`
became `github.com.sno.10-0-2-2.nip.io`, the node's own address. The default
`.test` domain never resolves, so the installer's name-resolution validations,
run from the discovery ISO, are ignored instead.

## Example

```yaml
- name: Create the assisted-installer resources
  ansible.builtin.include_role:
    name: openshift_assisted_sno
    tasks_from: infra
  vars:
    openshift_assisted_sno_name: sno-abc123
    openshift_assisted_sno_namespace: molecule
    openshift_assisted_sno_image_set: img4.22.22-x86-64-appsub
    openshift_assisted_sno_pull_secret: "{{ pull_secret_lookup }}"
    openshift_assisted_sno_ssh_public_key: "{{ lookup('ansible.builtin.file', key_path ~ '.pub') }}"

# Boot a VM from openshift_assisted_sno_iso_url and publish port 6443.

- name: Install the cluster
  ansible.builtin.include_role:
    name: openshift_assisted_sno
    tasks_from: install
  vars:
    openshift_assisted_sno_name: sno-abc123
    openshift_assisted_sno_namespace: molecule
    openshift_assisted_sno_api_endpoint:
      host: 10.10.9.20
      port: 31443
    openshift_assisted_sno_kubeconfig_path: /tmp/run/kubeconfig
```

The Molecule scenario `molecule/openshift-sno` is the reference consumer.

## Behavior

- Idempotent: `infra` and `destroy` converge to the same state on repeat runs.
  `install` waits on state and rewrites the same kubeconfig.
- Check mode is not supported; the waits depend on created resources.
- No rollback beyond `destroy`.

## License

MIT
