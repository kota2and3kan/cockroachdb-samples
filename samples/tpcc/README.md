# Run benchmark tool (TPC-C)

> **Note:** This sample requires a CockroachDB deployment in a local k8s. See the [README](../../README.md) in the repository root for setup instructions.

## Initialize TPC-C tables

```console
kubectl exec -it cockroachdb-client -n crdb -- ./cockroach workload init tpcc --warehouses 1 --drop 'postgresql://root@cockroachdb-public:26257?sslcert=cockroach-certs%2Fclient.root.crt&sslkey=cockroach-certs%2Fclient.root.key&sslmode=verify-full&sslrootcert=cockroach-certs%2Fca.crt'
```

## Run TPC-C queries

```console
kubectl exec -it cockroachdb-client -n crdb -- ./cockroach workload run tpcc --warehouses 1 --duration 300s 'postgresql://root@cockroachdb-public:26257?sslcert=cockroach-certs%2Fclient.root.crt&sslkey=cockroach-certs%2Fclient.root.key&sslmode=verify-full&sslrootcert=cockroach-certs%2Fca.crt'
```
