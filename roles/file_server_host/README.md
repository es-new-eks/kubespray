# file_server_host

## Revision history

| Date | Author | Change |
|---|---|---|
| 2026-12-03 | DeepSeek | Initial role for the plan C first-node offline file service. |

Pre-install static HTTP file server for the kubespray offline files tree.

The role runs on `groups['kube_control_plane'][0]` after the container engine
and before the `download` role. It starts an nginx container through the node
container runtime (systemd unit `eks-roller-file-server-host.service`) and
publishes the pre-staged `offline-files` tree read-only on port 8080. While
Kubernetes does not exist yet, `roles/download` fetches every binary from this
node by pointing the public base URLs at `files_repo`.

The post-install addon `kubernetes-apps/file_server` replaces this host service
with a hostNetwork Deployment on the same node, port, image and data directory.
It stops and disables this unit before creating the Pod. `scale.yml` does not
run either role, so new nodes keep downloading from the Pod without any extra
host service.

## Contract

| Item | Value |
|---|---|
| Node | first control-plane node (`groups['kube_control_plane'][0]`) |
| Port | `8080` |
| Files root on host | `/var/lib/eks-roller/files` (read-only mount) |
| Path inside nginx | `/srv/files` |
| Offline files tree | `<files root>/offline-files`, i.e. `/var/lib/eks-roller/files/offline-files` |
| Image | `docker.io/library/nginx:1.30.1-alpine` |
| Image tar | `/var/lib/eks-roller/assets/nginx.tar` |
| Health URL | `http://<node>:8080/healthz` -> `200` |
| File URL | `http://<node>:8080/offline-files/<original-domain>/...` |

`files_repo` is `http://<node>:8080/offline-files`. The offline files tree keeps
the original URL domains as top directories (`github.com/`, `dl.k8s.io/`,
`storage.googleapis.com/`, `get.helm.sh/`), which is exactly what
`contrib/offline/manage-offline-files.sh` (`wget -x`) produces.
`roles/kubespray_defaults/defaults/main/download.yml` rewrites the four base
URLs when `files_repo` is non-empty.

## Variables

| Variable | Default | Meaning |
|---|---|---|
| `file_server_host_enabled` | `false` | Install the host service |
| `file_server_host_runtime` | `docker` / `nerdctl` / `podman` | Container runtime based on `container_manager` |
| `file_server_host_name` | `eks-roller-file-server` | Container name |
| `file_server_host_unit_name` | `eks-roller-file-server-host` | systemd unit base name |
| `file_server_host_port` | `8080` | HTTP listen port |
| `file_server_host_health_path` | `/healthz` | Health endpoint |
| `file_server_host_files_dir` | `/var/lib/eks-roller/files` | Host data directory, mounted read-only |
| `file_server_host_offline_subdir` | `offline-files` | Offline files tree below the data directory |
| `file_server_host_container_root` | `/srv/files` | Mount point inside nginx |
| `file_server_host_config_dir` | `/etc/eks-roller/file-server` | Host directory with the rendered `nginx.conf` |
| `file_server_host_image` | `docker.io/library/nginx:1.30.1-alpine` | Image, must match the tar |
| `file_server_host_image_tar` | `/var/lib/eks-roller/assets/nginx.tar` | Offline image tar |
| `file_server_host_pull_image` | `false` | Explicit online mode; may pull the image |
| `file_server_host_preload_k8s_image` | `true` | Also load the image into the `k8s.io` containerd namespace for the addon Pod |
| `file_server_host_containerd_namespace` | `k8s.io` | Kubelet containerd namespace |
| `file_server_host_wait_timeout` | `60` | Port wait timeout in seconds |
| `file_server_host_node_name` | first control-plane node | Node that serves the files |
| `file_server_host_address` | `ansible_host` of the first control-plane node | Address reported for `files_repo` |
| `file_server_host_skip_when_pod_present` | `true` | Skip the host unit when the addon Deployment already exists |
| `file_server_host_pod_namespace` | `kube-system` | Namespace used for the handoff detection |

## Two offline modes

The role serves the plan C `files_repo` mode only. Do not enable
`download_offline` for it:

| Mode | Enabled by | Download behaviour |
|---|---|---|
| `files_repo` (plan C) | `files_repo: "http://<first-node>:8080/offline-files"` | `roles/download` fetches every binary over HTTP from this node; `download_offline` stays `false` |
| pre-staged cache | `download_offline: true` | `get_url` is never executed; every `downloads_file.dest` must already exist on the node with the matching checksum |

`files_repo` never enables `download_offline` and the role never needs
`download_offline`. In `files_repo` mode the kubeadm etcd tarball checksum is
resolved to the real checksum, so repeated downloads short-circuit on the
internal file server instead of downloading the tarball again. The strict
model also honours an explicit `etcd_digest_checksum` override.

## Usage

Enable the role in the inventory (or as extra vars). `download_offline` is not
part of the plan C contract, only `files_repo` is:

```yaml
file_server_host_enabled: true
file_server_host_files_dir: /var/lib/eks-roller/files
file_server_host_image_tar: /var/lib/eks-roller/assets/nginx.tar
files_repo: "http://10.0.0.11:8080/offline-files"
```

Then run the cluster playbook as usual:

```bash
ansible-playbook -i inventory/mycluster/inventory.ini playbooks/cluster.yml
```

The role is tagged `file-server-host`:

```bash
ansible-playbook -i inventory/mycluster/inventory.ini playbooks/cluster.yml --tags file-server-host
```

The role fails fast when:

- the data directory or its `offline-files` tree is missing;
- the image tar is configured but missing;
- the image is neither loaded nor pullable offline (`file_server_host_pull_image=false`).

## Handoff to the Pod

`roles/kubernetes-apps/file_server` is gated by `file_server_enabled`. When it
runs, it stops and disables `eks-roller-file-server-host.service`, waits until
port 8080 is released, then creates the hostNetwork Deployment. On later
`cluster.yml` runs the host role detects the Deployment through
`kubectl get deployment` and leaves the Pod in place instead of recreating the
host unit.

Manual rollback to the host service:

1. set `file_server_enabled: false`;
2. delete the Deployment (`kubectl -n kube-system delete deployment eks-roller-file-server`);
3. rerun the playbook, the host role starts the systemd unit again.

If the Pod rollout fails, the addon restarts the host unit (when it exists on
the node) so the offline files stay available.

The addon uses the same `eks-roller-file-server-host` unit name, port
`8080`, files directory `/var/lib/eks-roller/files` and image as this role.
Override `file_server_host_unit_name`, `file_server_host_port`,
`file_server_host_files_dir`, `file_server_host_image` and the addon
`file_server_host_unit_name`, `file_server_port`, `file_server_host_path`,
`file_server_image` together when changing the contract.

## Test evidence

Static validation on 2026-12-03 (no real deployment in this change):

- `ansible-playbook --syntax-check playbooks/cluster.yml` with the sample
  inventory and `file_server_host_enabled=true`;
- Jinja2 parsing of every template;
- role runs only on the first control-plane node and is skipped when
  `file_server_host_enabled=false`.

Real-node evidence (image load, `/healthz` 200, systemd restart, Pod handoff,
rollback) is expected from the lab run and is not claimed here.
