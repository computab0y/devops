# File gateway on/off

`filegateway.yml` turns the SFTP file gateway on or off by scaling its deployments in the
`filegateway` project (see `operators/subscription/filegateway/`).

| `filegateway_state` | Effect |
|---|---|
| `enabled` (default) | Scales `filegw-processor`, then `filegw-gateway`, to 1, and waits until SFTP on `62.84.179.61:30022` answers |
| `disabled` | Scales `filegw-gateway`, then `filegw-processor`, to 0, and waits until the SFTP port closes |

Turning it off cuts SFTP users off straight away: the deployments use the Recreate strategy,
so there is no overlap. Files already in the bucket are kept; anything left in `submission/` is
processed once the processor comes back.

Running `oc apply -k operators/subscription/filegateway/base` sets both deployments back to 1
replica, because the manifests pin `replicas: 1`.

## Run from the command line

Needs `ansible-core`, the `kubernetes.core` collection and the Python `kubernetes` library.
It uses your current `oc login`:

```bash
ansible-playbook filegateway.yml -e filegateway_state=disabled
ansible-playbook filegateway.yml -e filegateway_state=enabled
ansible-playbook filegateway.yml -e filegateway_state=disabled --check   # dry run
```

## Run from AWX

The `awx-awx-ee` execution environment already has `kubernetes.core`.

1. `oc apply -f rbac.yaml`. This creates the `awx-filegateway` service account, which can only
   read and scale the two file gateway deployments.
2. Create a credential of type **OpenShift or Kubernetes API Bearer Token**:
   - API endpoint: `https://kubernetes.default.svc` (AWX jobs run inside the cluster)
   - Token: `oc -n awx get secret awx-filegateway-token -o jsonpath='{.data.token}' | base64 -d`
   - Certificate: `oc -n awx get secret awx-filegateway-token -o jsonpath='{.data.ca\.crt}' | base64 -d`
3. Create a project pointing at this repo, and use the built-in **Demo Inventory** (localhost).
4. Create a job template: playbook `ansible/filegateway/filegateway.yml`, with the credential from step 2.
5. Add a survey: variable `filegateway_state`, multiple choice, `enabled` / `disabled`.

## Variables

| Variable | Default |
|---|---|
| `filegateway_namespace` | `filegateway` |
| `filegateway_deployments` | `[filegw-processor, filegw-gateway]` (order for turning on) |
| `filegateway_sftp_host` / `filegateway_sftp_port` | `62.84.179.61` / `30022` |
| `filegateway_wait_seconds` | `600` (the node is slow to start pods) |
