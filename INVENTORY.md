# INVENTORY.md — namespace ↔ app map

Tree of every namespace in this repo (`kubernetes/apps/`) and the apps/charts deployed into it, each annotated with a single word describing what it is.
`(✗)` = present in-tree but **not deployed**: commented out in the owning `kustomization.yaml`, not referenced anywhere, or a Flux `Kustomization` with `suspend: true`.
Generated from the manifests (`kustomization.yaml` + `ks.yaml` + `namespace.yaml`), cross-checked against the live `cluster-apps` inventory on the `prod` cluster.

```
prod cluster (bornav/fluxcd @ main)
│   delivery: GitRepository fluxcd-kubernetes → ks `cluster` (kubernetes/flux)
│             → ks `cluster-apps` (path ./kubernetes/apps, prune, sops-age)
│   NOTE: there is no kubernetes/apps/kustomization.yaml — the section-level
│         kustomization.yaml files below are the actual wiring points.
│
├── kube-system/                                  → namespace: kube-system (no namespace.yaml)
│   ├── cilium/                   networking      (CNI 1.20.5, LB IP pools; also creates ns cilium-secrets)
│   ├── metrics-server/           metrics
│   ├── reloader/                 reload          (configmap/secret → pod restarts)
│   ├── snapshot-controller/      snapshots       (CSI volume snapshots)
│   ├── descheduler/              scheduling
│   ├── spegel/         (✗ susp)  mirror          (registry P2P mirror; wired but suspended)
│   ├── csi-driver-nfs/ (✗)       csi             (commented in section kustomization)
│   ├── csi-driver-smb/ (✗)       csi             (commented in section kustomization)
│   ├── linstor-scheduler/ (✗)    scheduler       (unreferenced)
│   ├── stork-scheduler/  (✗)     scheduler       (unreferenced)
│   ├── kube-scheduler/   (✗)     scheduler       (unreferenced linstor experiment, dup of above)
│   └── serving-secret/   (✗)     certificates    (PushSecret → Vault serving certs; unreferenced)
│
├── flux-system/                                  → namespace: flux-system
│   ├── flux-operator/            gitops          (flux-operator chart)
│   ├── flux-instance/            gitops          (controllers, flux-instance chart)
│   ├── weave-gitops/     (✗)     ui              (commented + suspended)
│   └── capacitor/        (✗)     diff            (commented; OCIRepo still live in-cluster)
│
├── network/                                      → namespace: network
│   ├── traefik/traefik/          ingress         (traefik-base + traefik-addons: headers, plugin-forward-auth)
│   ├── nginx/nginx-ingress/      ingress         (nginx-external: ingress-nginx LB, secondary)
│   ├── dns/external-dns/ (✗ susp) dns            (wired but suspended)
│   ├── home-local-wireguard-connection/ vpn      (wireguard tunnel to home LAN)
│   │   └── old_wireguard-home/ (✗) vpn           (superseded, commented + suspended)
│   ├── network-forward/          forwarding      (tcpforwarder)
│   ├── netshoot/                 debug
│   ├── socat/          (✗)       forwarding      (unreferenced)
│   └── teleport/       (✗)       access          (empty dir)
│
├── xauth/                                        → namespace: xauth
│   ├── external-secrets/         secrets         (base + vault stores + vault-backup; ClusterSecretStores → Vault)
│   ├── cert-manager/             certificates    (base + addons + prod-cert; addons/certificates: staging on, prod off)
│   ├── reflector/                sync            (cross-namespace secret/configmap mirroring)
│   ├── keycloak/                 auth            (keycloak-operator + keycloak realm/app)
│   ├── authentik/        (✗ susp) auth           (wired + suspended; targetNamespace is network, not xauth!)
│   └── infisical/        (✗)     secrets         (unreferenced: release + storage + backups)
│
├── storage/                                      → namespace: storage
│   ├── longhorn-system/          storage         (longhorn-system-base; addons (✗ susp))
│   ├── openebs/                  storage         (hostpath LocalPV)
│   ├── volsync/                  backups         (PVC copy/replication)
│   ├── cloudnative-pg/           postgres        (operator + barman-cloud plugin; grafana-dashboard (✗ susp))
│   ├── cnpg-watchdog/            watchdog        (CNPG self-healing: crashloop replica remediation (DRY_RUN) + cluster-health alerts → ntfy; ks + rbac)
│   ├── harbor/           (✗)     registry        (commented + suspended: harbor + harbor-backups)
│   │   └── remote-access/ (✗)    exposure        (storage-ns variant; the LIVE shim lives in apps/tunnel/harbor)
│   ├── rook-ceph/        (✗)     storage         (unreferenced; app + app_old)
│   └── linstore/         (✗)     storage         (linstor-cluster HelmRelease, unreferenced)
│
├── observability/                                → namespace: observability
│   ├── grafana/                  dashboards      (grafana-operators: alloy-operator; grafana-apps: tempo LB;
│   │                                              grafana-instances (✗ susp))
│   ├── otel/                     telemetry       (operator + collector + ingest middleware, Traefik api-key auth)
 │   ├── portainer/        (✗ susp) management    (portainer-agent-remote LB; ks portainer-app suspended — agent deployment still live)
│   ├── kube-prometheus-stack/ (✗ susp) monitoring (wired but suspended, incl. prom-rules)
│   ├── jaeger/           (✗ susp) tracing        (wired but suspended; helmrelease still live)
│   ├── signoz/           (✗ susp) observability   (wired but suspended)
│   ├── zipkin/           (✗ susp) tracing        (wired but suspended)
│   ├── kubernetes-dashboard/ (✗) dashboard       (unreferenced + suspended; its oauth2-proxy still live in ns)
│   ├── istio/            (✗)     mesh            (unreferenced; targetNamespace istio-system)
│   └── rancher/          (✗)     platform        (unreferenced + suspended)
│
├── velero/                                       → namespace: velero (namespace live)
│   └── velero/           (✗)     backups         (ks commented in section kustomization)
│
├── devops-tools/                                 → namespace: devops-tools (namespace live, nothing else wired)
│   ├── jenkins/          (✗)     ci              (ks.yaml commented)
│   ├── actions-runner-controller/ (✗) ci         (github-actions + runners, commented)
│   └── (renovate/ removed entirely in 1204b020 "removind renovate to stop the annoying updates";
│        a stale renovate-app block lingers in the commented ks.yaml)
│
├── default/                                      → namespace: default (only namespace.yaml is wired)
│   ├── nginx/          (✗)       ingress         (unreferenced)
│   ├── pvc-test/       (✗)       test            (unreferenced)
│   └── sample-dokuwiki/ (✗)      wiki            (unreferenced demo)
│
└── apps/                                         → namespace: apps   (shared catch-all)
    ├── dashboard/dashboard/      dashboard       (gethomepage homepage, ks dashboard-app)
    ├── element/                  chat            (Element web client)
    ├── excalidraw/               whiteboard
     ├── it-tools/       (✗ susp)  toolbox         (dev utilities web UI; ks suspended — deployment still live as leftover)
    ├── teamspeak/                voice           (app + backups + storage ks)
    ├── matrix/         → apps-matrix  chat       (synapse + MAS + whatsapp-bridge + CNPG pg;
    │                                              ks matrix-apps + matrix-databases, see CUTOVER.md)
    ├── ntify/          → apps-ntify   push       (ntfy, UnifiedPush distributor)
    ├── navidrome/      (✗ susp)  music           (ks suspended; deployment still live as leftover)
    ├── nextcloud/      (✗)       files           (unreferenced + suspended)
    ├── seafile/        (✗)       sync            (unreferenced + suspended)
    ├── filestash/      (✗)       files           (docker-compose only, no manifests)
    ├── headscale-ui/   (✗)       vpn-ui          (unreferenced)
    └── tunnel/                   exposure        (remote-access ingress/LB shims; targetNamespace ≠ apps)
        ├── jellyfin/   → apps-media-stack        media      (server itself not in this repo)
        ├── immich/     → apps-immich             photos     (server itself not in this repo)
        ├── openwebui/  → apps-ai-stack           chat       (stack itself not in this repo)
        ├── harbor/     → apps                    registry   (remote access for harbor on local cluster)
        ├── minio-s3/   → apps                    s3         (S3 endpoint exposure)
        └── tachi/      (✗ susp)  reader          (wired but suspended)
```

Legend: **one word = purpose** · `(✗)` = deliberately not deployed (commented in the owning `kustomization.yaml`, unreferenced, or `suspend: true` in `ks.yaml`).

Quirks to remember:
- **dir name ≠ namespace name**: `matrix/` → `apps-matrix`, `ntify/` → `apps-ntify`, tunnel shims → `apps-*`; trust `targetNamespace:` in `ks.yaml` / `namespace:` in the app `kustomization.yaml`.
- `authentik-base` targets namespace **network**, not xauth.
- Namespaces live in-cluster with **no manifests in this repo**: `cilium-secrets` (created by the cilium chart), `apps-ai-stack`, `apps-immich`, `apps-media-stack` (only their tunnel shims are here; the workloads run from elsewhere).
 - Some suspended/orphaned apps still have **leftover live objects** in-cluster (navidrome deployment, it-tools deployment, portainer-agent-remote deployment, kubernetes-dashboard's oauth2-proxy, jaeger helmrelease, capacitor OCIRepo).
- Suspend state lives only in `ks.yaml` — never in the app manifests.
