# k3s → Talos migration

Moved the homelab off the old k3s cluster (`infra31-38`) onto Talos Linux. Cut over 2026-10-05; the
old cluster, its BGP peers and GPU VM 110 are gone. Work happens on `main` (the `migration` branch
is stale since 2026-10-01). Remaining items are under [Open](#open).

## Current state

|               |                                                                                        |
| ------------- | -------------------------------------------------------------------------------------- |
| Versions      | Talos `v1.15.0`, Kubernetes `v1.38.0` (`talos/versions.yaml`; tuppr rolls upgrades)    |
| Networks      | nodes/infra `10.10.2.0/24`; VIPs `10.10.10.0/24` (BGP-routed)                          |
| Control plane | 3 VMs `infra1/2/3` on Proxmox `infra-vm`, `10.10.2.11-13/24`, 4 vCPU / 8 GiB           |
| Workers       | `infra4` (2× RTX 5090, 12 vCPU / 128 GiB), `infra5/6/7` (16 vCPU / 96 GiB); `.14-17`   |
| Endpoint      | `infra-adm`: StaticHostConfig on nodes, Cilium BGP VIP 10.10.10.10 for clients         |
| CNI           | Cilium, native routing + BGP peering with the UniFi gw (AS65000 @ `10.10.2.1`)         |
| GitOps        | ArgoCD app-of-apps from `kubernetes/bootstrap/` (`root-app` → `apps/`)                 |
| Storage       | proxmox-csi zvols (`local-db` / `local-data` / `local-s3`); see `STORAGE.md`           |
| Provisioning  | `tofu/` (bpg/proxmox); Talos config `talos/` via `just talos`                          |
| Secrets       | SOPS + age (`talos/secrets.yaml`, `tofu/proxmox.sops.yaml`); Sealed Secrets in-cluster |

## Status

- [x] `tofu/` provisions the CP and worker VMs (q35/OVMF, zvol on `local-vms`, MAC
      `52:54:00:0a:02:1x`, watchdog, guest-agent)
- [x] Talos config VM-adapted (static addressing, virtio NIC alias, disk selector, SOPS-rendered
      secrets)
- [x] Cluster bootstrapped (Talos 1.14 / k8s 1.37), since upgraded to Talos 1.15 / k8s 1.38
- [x] **A.** Cilium deployed; BGP peering with `10.10.2.1` established
- [x] **B.** socat `kube-api-proxy` dropped (see [B](#b-api-endpoint))
- [x] **C.** Bootstrap CRDs (prometheus-operator etc.)
- [x] **D.** CoreDNS deployed (`apps/coredns`)
- [x] **E.** ArgoCD deployed, app-of-apps adopted Cilium and CoreDNS
- [x] Workers `infra4-7` applied and Ready
- [x] `apps/nvidia-gpu-operator` retargeted to Talos (DRA, NRI toolkit)
- [x] DNS cut over, old cluster retired (incl. GPU VM 110 → `infra4`)
- [x] Storage: proxmox-csi zvols + kopiur/RustFS backups; rook-ceph and Miroir/DRBD dropped

## Open

- **RPi5 workers** (arm64): not tofu — flash the Talos arm64 SBC image. Needs an arm64 schematic
  (`nodes/workers/<node>.schematic.yaml.j2`) and arm64-safe scheduling (`kubernetes.io/arch`
  nodeAffinity or multi-arch images).

## Notes

### B. API endpoint

The `10.10.10.x` VIPs can't be a Talos `Layer2VIPConfig` (ARP needs the VIP in the node subnet), and
Talos-native BGP would open a second session to the gateway from the same node IPs as Cilium's,
which the gateway rejects. So `infra-adm` / `10.10.10.10` is a Cilium BGP `LoadBalancer` Service
(`apps/cilium/overlays/prod/kube-api-proxy.yaml`) selecting the host-network kube-apiservers
(`k8s-app=kube-apiserver`, `externalTrafficPolicy: Local`). Nodes don't depend on it: they resolve
`infra-adm` to `10.10.2.11-13` via StaticHostConfig and use KubePrism; `StaticEndpointsConfig`
covers trustd/etcd joins.

### NVIDIA on Talos

Talos 1.15's `nvidia-container-toolkit-production` extension is driver userspace only (no
`nvidia-container-runtime`, no CRI drop-in, no `nvidia` RuntimeClass). The GPU operator installs the
toolkit under `/var/lib/nvidia` and hooks containerd via NRI (`toolkit.enabled`, `cdi.enabled`,
`cdi.nriPluginEnabled`, `hostPaths.driverInstallDir: /usr/local`; the driver is detected as
`pre-installed`). Kernel modules come from `nvidia-open-gpu-kernel-modules-production`
(595.112.13; Blackwell GB202 is open-module only).
`infra4` is tainted `nvidia.com/gpu=present:NoSchedule`.

GPUs are allocated via **DRA**: device plugin off, `dra-driver-nvidia-gpu` (`nvidiaDriverRoot:
/usr/local`, `consumableShares: memory`). Claims live in `apps/resource-claims`:
`media/transcode-gpu` (GPU 0, 1Gi, shared by all transcoders) and `llm/llm-gpu0|llm-gpu1|llm-gpus`.
The `wolf-nvidia-driver` image is tagged per Talos release and must match the node's driver.

## Bring-up reference

- **Proxmox token** (`tofu@pve!controlplane`, role `TofuProvision`) needs `SDN.Use` on PVE 9 for
  bridge assignment (plain bridges are in the `localnetwork` SDN zone), and `Mapping.Use` +
  `Mapping.Audit` for `infra4`'s GPU passthrough (a token can't set a raw `hostpci` path — only a
  PVE PCI _resource mapping_; `gpu0`/`gpu1` created as root). Add any further privileges hit during
  `tofu apply` to `tofu/README.md`.
- **First `apply-config`** is `--insecure` to the node's _maintenance_ DHCP IP (`10.10.2.121-123`);
  the static `.11-.13` only exists after the config installs and the node reboots, after which the
  API needs mTLS (`talosconfig`). Workers just join — no `bootstrap`.
- **talosconfig:**
    ```sh
    sops decrypt talos/secrets.yaml > /tmp/s.yaml
    talosctl gen config main https://infra-adm:6443 --with-secrets /tmp/s.yaml \
      --talos-version "$(yq -r .version.talos talos/versions.yaml)" \
      --output-types talosconfig -o talosconfig
    rm /tmp/s.yaml
    talosctl config endpoint 10.10.2.11 10.10.2.12 10.10.2.13
    ```
- **etcd CA** lives in `EtcdCAConfig` as raw PEM; the `template` recipe base64-decodes
  `certs.etcd` from `secrets.yaml`. After `talosctl rotate-ca --etcd`, copy the new CA back into
  `secrets.yaml` before the next `apply-config`, or it reverts.
- **Disk selector** must exclude the ISO's loop/cdrom: `!disk.readonly && !disk.cdrom && disk.size >
  10u * GB`.
- **Cilium on Talos** needs `cgroup.autoMount.enabled: false`, a capability set without
  `SYS_MODULE`, `socketLB.hostNamespaceOnly: true` (for Talos `forwardKubeDNSToHost`), and
  `k8sServiceHost: localhost` / `k8sServicePort: 7445` (KubePrism). Never set
  `k8s-api-server-urls`: the agents then switch to the `kubernetes` ClusterIP and deadlock when all
  apiservers restart at once.
- **Control-plane applies:** roll one node at a time and wait for that apiserver to actually restart
  before the next; back-to-back applies restart all three together.
- **Full shutdown:** `just talos shutdown-cluster`. Never Proxmox "Stop" — use "Shutdown" (ACPI)
  or the recipe. A guest reboot keeps the QEMU process; disk hotplug leftovers or `affinity` / `vga`
  changes need a full VM stop+start.
- **`tofu/terraform.tfstate`** is committed, encrypted (OpenTofu native `aes_gcm`/`pbkdf2`,
  passphrase in `proxmox.sops.yaml`). Re-commit after every `just tofu apply`. Losing the age key =
  unrecoverable state and secrets.
- **CPU affinity (idle-power tuning, 2026-09-23):** host is a single-socket EPYC 7J13, 8 CCDs × 8
  physical cores (64c/128t, SMT siblings are `N`/`N+64` — confirmed via
  `/sys/.../cache/index3/shared_cpu_list`, not the interleaved scheme). `qm set <id> -affinity
  <cpuset>` only writes config — confirmed by testing live on infra1: `taskset -pc <pid>` was
  unchanged after `qm set` with the VM still running. It only takes effect on the next VM start
  (full stop+start, not a guest-level reboot, since it's applied at QEMU-process-launch time).
  Goal: pack pinned work onto as few CCDs as possible so whole CCDs can stay fully idle (CCD-level
  power gating saves far more than per-core C-states — this host's `cpuidle` only exposes shallow
  C1/C2, no C6, likely a BIOS power profile limit, unconfirmed). Layout:
    - CCD0 (`0-7,64-71`): all 3 control-plane nodes together (`infra1: 0-1,64-65`,
      `infra2: 2-3,66-67`, `infra3: 4-5,68-69`) — keeps etcd on one L3 domain, nothing else pinned
      here.
    - CCD1 (`8-15,72-79`): infra4 (GPU worker) alone, isolated (`8-13,72-77`).
    - CCD2/3/4: infra5/6/7 one full CCD each, exclusive (`16-23,80-87` / `24-31,88-95` /
      `32-39,96-103`). Workers dropped from 24 to 16 vCPUs (`worker_cpu_cores` in
      `terraform.tfvars`) so each one is exactly 8 physical cores = one whole CCD, instead of 12
      (1.5 CCDs, forcing a shared boundary between workers). A deliberate capacity-for-power
      tradeoff, not just a pinning detail.
    - CCD5, CCD6, CCD7: fully unpinned — 24 physical cores / 48 threads with nothing scheduled
      there by any VM. CCD7 is the actual power-gating candidate.
    - Leftover cracks in CCD0/CCD1 (`6-7,14-15,70-71,78-79`, 4 cores) are the host/ZFS ARC
      reserve — not pinned to anything, just left unclaimed.

  `cpu.affinity` can't be tofu-managed: Proxmox restricts writing it to password/ticket auth, and
  API tokens (including `tofu@pve!controlplane`) can never set it — no privilege fixes this
  (unlike `hostpci`'s PCI-mapping workaround). Confirmed against a live apply and matches a known
  upstream report (bpg/terraform-provider-proxmox#1180). `main.tf` has `lifecycle { ignore_changes =
  [cpu[0].affinity] }` on the VM resource so `tofu apply` stops trying to reconcile it. Stays
  purely imperative via `qm set <id> -affinity <cpuset>`, applied by hand after any resize.
