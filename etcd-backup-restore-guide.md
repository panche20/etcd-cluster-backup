# etcd Backup and Restore Guide (etcd 3.6.x)

This guide documents the backup and restore procedure used on a
single-control-plane kubeadm test cluster.

> **Environment note:** The endpoint and certificate paths below are
> specific to this lab. Confirm them against your own
> `/etc/kubernetes/manifests/etcd.yaml` before running these commands on
> another cluster.
>
> **Important:** This is a lab procedure. Restoring etcd is destructive
> and replaces the current cluster state with the state contained in the
> snapshot. Keep a separate copy of the snapshot and the existing data
> directory until recovery is fully verified.

## 1. Check etcd endpoint health

``` bash
sudo etcdctl \
  --endpoints=https://172.31.17.254:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/apiserver-etcd-client.crt \
  --key=/etc/kubernetes/pki/apiserver-etcd-client.key \
  endpoint health
```

Expected output:

``` text
https://172.31.17.254:2379 is healthy: successfully committed proposal: took = 6.500258ms
```

## 2. Take an etcd snapshot

``` bash
sudo ETCDCTL_API=3 etcdctl \
  --endpoints=https://172.31.17.254:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/apiserver-etcd-client.crt \
  --key=/etc/kubernetes/pki/apiserver-etcd-client.key \
  snapshot save /tmp/etcd-backup.db
```

Example output:

``` text
{"level":"warn","ts":"2026-12-19T10:29:21.150145Z","caller":"flags/flag.go:94","msg":"unrecognized environment variable","environment-variable":"ETCDCTL_API=3"}
{"level":"info","ts":"2026-12-19T10:29:21.151945Z","caller":"snapshot/v3_snapshot.go:83","msg":"created temporary db file","path":"/tmp/etcd-backup.db.part"}
{"level":"info","ts":"2026-12-19T10:29:21.156368Z","logger":"client","caller":"v3@v3.6.4/maintenance.go:236","msg":"opened snapshot stream; downloading"}
{"level":"info","ts":"2026-12-19T10:29:21.160663Z","caller":"snapshot/v3_snapshot.go:96","msg":"fetching snapshot","endpoint":"https://172.31.17.254:2379"}
{"level":"info","ts":"2026-12-19T10:29:21.271751Z","logger":"client","caller":"snapshot/v3_snapshot.go:111","msg":"fetched snapshot","endpoint":"https://172.31.17.254:2379","size":"15 MB","took":"119.877829ms","etcd-version":"3.6.0"}
{"level":"info","ts":"2026-12-19T10:29:21.271936Z","caller":"snapshot/v3_snapshot.go:121","msg":"saved","path":"/tmp/etcd-backup.db"}
Snapshot saved at /tmp/etcd-backup.db
Server version 3.6.0
```

> **Note:** The `ETCDCTL_API=3` environment variable is unnecessary with
> etcd 3.6 because the v3 API is the default. The warning shown above is
> therefore not needed in a cleaned-up version of this command. The
> snapshot operation itself completed successfully.

## 3. Verify the snapshot using etcdutl

``` bash
sudo etcdutl --write-out=table snapshot status /tmp/etcd-backup.db
```

Example output:

``` text
+----------+----------+------------+------------+---------+
|   HASH   | REVISION | TOTAL KEYS | TOTAL SIZE | VERSION |
+----------+----------+------------+------------+---------+
| 7e8cc055 |    45950 |        648 |      15 MB |   3.6.0 |
+----------+----------+------------+------------+---------+
```

## 4. Prepare for restoration

Create a directory to preserve the static Pod manifests:

``` bash
sudo mkdir -p /root/k8s-manifests-backup
```

Stop kubelet:

``` bash
sudo systemctl stop kubelet
```

Move the etcd and API server manifests out of the static Pod manifest
directory:

``` bash
sudo mv /etc/kubernetes/manifests/etcd.yaml \
  /root/k8s-manifests-backup/

sudo mv /etc/kubernetes/manifests/kube-apiserver.yaml \
  /root/k8s-manifests-backup/
```

Inspect the running containers:

``` bash
sudo crictl ps
```

Confirm that the etcd and kube-apiserver containers have stopped before
continuing.

## 5. Preserve the existing etcd data directory

``` bash
sudo mv /var/lib/etcd /var/lib/etcd-old
```

Keep this old directory until the restore and cluster verification are
complete.

## 6. Restore the snapshot using etcdutl

``` bash
sudo etcdutl snapshot restore /tmp/etcd-backup.db \
  --data-dir=/var/lib/etcd
```

> **Restore configuration note:** This is the minimal restore command
> used in the lab. For a production-grade recovery, inspect the original
> etcd static Pod manifest and explicitly supply the member name,
> initial cluster, initial peer URLs, and cluster token to
> `etcdutl snapshot restore`. For Kubernetes, also plan an appropriate
> revision bump and mark the restored revision compacted
> (`--bump-revision` and `--mark-compacted`) to prevent stale watches
> after revision rollback. Do not copy example member names or URLs
> without checking the actual manifest.

## 7. Bring etcd back online

Move the etcd manifest back:

``` bash
sudo mv /root/k8s-manifests-backup/etcd.yaml \
  /etc/kubernetes/manifests/
```

Start kubelet:

``` bash
sudo systemctl start kubelet
```

Check that the etcd container is running:

``` bash
crictl ps | grep etcd
```

## 8. Verify etcd health after restoration

``` bash
sudo etcdctl \
  --endpoints=https://172.31.17.254:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/apiserver-etcd-client.crt \
  --key=/etc/kubernetes/pki/apiserver-etcd-client.key \
  endpoint health
```

Check endpoint status:

``` bash
sudo etcdctl \
  --endpoints=https://172.31.17.254:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/apiserver-etcd-client.crt \
  --key=/etc/kubernetes/pki/apiserver-etcd-client.key \
  endpoint status --write-out=table
```

## 9. Bring the Kubernetes API server back online

Restore the API server manifest:

``` bash
sudo mv /root/k8s-manifests-backup/kube-apiserver.yaml \
  /etc/kubernetes/manifests/
```

Check the API server container:

``` bash
crictl ps | grep kube-apiserver
```

## 10. Verify Kubernetes cluster recovery

Check system Pods:

``` bash
kubectl get pods -n kube-system
```

Check nodes:

``` bash
kubectl get nodes
```

Check component status:

``` bash
kubectl get componentstatuses
```

> **Modern health-check note:** `kubectl get componentstatuses` is
> deprecated. Prefer checking the API server health endpoints, for
> example `kubectl get --raw='/readyz?verbose'`, alongside node, Pod,
> and workload checks.

## Command reference: etcdctl vs etcdutl

  Operation                        Tool
  -------------------------------- -----------
  Endpoint health                  `etcdctl`
  Endpoint status                  `etcdctl`
  Online snapshot save             `etcdctl`
  Snapshot status / verification   `etcdutl`
  Snapshot restore                 `etcdutl`

-   `etcdctl` communicates with a running etcd server.
-   `etcdutl` performs offline snapshot and data-directory operations.
