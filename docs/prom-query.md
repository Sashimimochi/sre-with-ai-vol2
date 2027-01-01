## よく使うPromQL集

### 【CPU使用率(Pod別)】
```promql
sum(max by (cluster, namespace, pod, container)(node_namespace_pod_container:container_cpu_usage_seconds_total:sum_rate5m{namespace="monitoring"})) by (pod)
```

### 【メモリ使用率(%)】
```promql
sum(max by (cluster, namespace, pod, container)(container_memory_working_set_bytes{job="kubelet", metrics_path="/metrics/cadvisor", namespace="monitoring", container!="", image!=""})) by (pod)
```

chaos-exporter特有のメトリクス

- 'cpu_usage_percent', 'CPU usage percentage'
- 'memory_usage_bytes', 'Memory usage in bytes'
- 'disk_io_ops', 'Disk I/O operations per second'
- 'http_requests_total', 'Total HTTP requests'
- 'network_transmit_bytes_total', 'network transmit bytes'
- 'network_receive_bytes_total', 'network receive bytes'
