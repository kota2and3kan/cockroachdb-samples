# CockroachDB Samples

This repository contains sample configurations for testing CockroachDB on local k8s like minikube, kind, k3s, and so on. For testing purposes only. Not for production use.

## Deploy CockroachDB on Kubernetes

### Deploy a CockroachDB cluster

1. Create a namespace.

    ```console
    kubectl create ns crdb
    ```

1. Set labels to Kubernetes nodes.

    ```console
    kubectl label nodes --all topology.kubernetes.io/region=local topology.kubernetes.io/zone=local
    ```

1. Deploy a CockroachDB Operator by using Helm.

    ```console
    helm repo add cockroachdb https://charts.cockroachdb.com/v2
    ```

    ```console
    helm repo update cockroachdb
    ```

    ```console
    helm install cockroachdb-operator cockroachdb/cockroachdb-operator-chart -f ./cockroachdb-operator.yaml -n crdb --version 1.2.0
    ```

1. Deploy a CockroachDB cluster by using Helm.

    ```console
    helm install cockroachdb cockroachdb/cockroachdb-chart -f ./cockroachdb.yaml -n crdb --version 26.4.4
    ```

### Deploy a client pod

```console
kubectl apply -f ./client.yaml -n crdb
```

### [Optional] Access CockroachDB (Run SQL CLI)

```console
kubectl exec -it cockroachdb-client -n crdb -- ./cockroach sql --certs-dir=./cockroach-certs --host=cockroachdb-public --database=defaultdb
```

### [Optional] Access DB Console through https://localhost:8080.

```console
kubectl port-forward svc/cockroachdb-public 8080:8080 -n crdb
```

> **Note:** The `username / password` is `goki / buri`.

## Samples

After you deploy the CockroachDB cluster and the client pod, you can run the following samples:

### Run benchmark tool (TPC-C)

See [README](./samples/tpcc/README.md) in the `./samples/tpcc/` directory.

### See execution plan by using `EXPLAIN` and `EXPLAIN ANALYZE` with TPC-C tables

See [README](./samples/execution-plan/README.md) in the `./samples/execution-plan/` directory.

## Clean up CockroachDB cluster and client

```console
kubectl delete -f ./client.yaml -n crdb
```
```console
helm uninstall cockroachdb -n crdb
```
```console
helm uninstall cockroachdb-operator -n crdb
```
```console
kubectl delete ns crdb
```
