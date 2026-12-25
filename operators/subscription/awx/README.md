# AWX 24.6.1 (upstream of Ansible Automation Platform controller)

AWX operator 2.19.1, installed with kustomize from upstream (AWX is not in the OKD catalogs,
and the AAP operator needs a Red Hat subscription; see `../aap/`).

Sized for the single-node OKD cluster: about 0.4 CPU / 1.2 GiB requested, 10 Gi Postgres on
`ceph-block`.

## Install

```bash
oc apply -k base/                      # namespace awx, CRDs, operator
oc -n awx rollout status deploy/awx-operator-controller-manager
oc apply -k instance/
oc -n awx logs -f deploy/awx-operator-controller-manager -c awx-manager   # first run takes several minutes
```

## Log in

```bash
oc get route awx -n awx -o jsonpath='https://{.spec.host}{"\n"}'
oc get secret awx-admin-password -n awx -o jsonpath='{.data.password}' | base64 -d; echo
```

User: `admin`.

## Notes

- `gcr.io/kubebuilder/kube-rbac-proxy` no longer exists, so `base/` rewrites it to
  `quay.io/brancz/kube-rbac-proxy:v0.15.0`.
- Postgres is on `ceph-block`. `local-path` would be faster (Ceph reads were 150-300 ms against
  ~36 ms on the raw disk, Dec 2026), but its helper pod can't create directories under `/opt` on
  SCOS, so it has never provisioned a volume here.
- The operator runs without leader election (`base/` patch): the API server is slow enough that
  lease renewals time out and the operator kept restarting.
- Job pods run in `awx` and are not covered by the requests above; each running job adds an
  EE pod (about 0.5-1 CPU at peak). The node has little CPU headroom, so keep job concurrency low.
- Upstream AWX has made no release since July 2024 while the project is reworked.
