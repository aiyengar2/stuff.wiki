Context: https://github.com/rancher/rancher/issues/31742#issuecomment-809678512

### Time Series Used For Node Exporter today 

** NOTE: does not include higher-order series that are composed of these metrics **

```
node_cpu_seconds_total => windows_cpu_time_total

node_load1 => avg_over_time(windows_system_processor_queue_length[1m])
node_load5 => avg_over_time(windows_system_processor_queue_length[5m])
node_load15 => avg_over_time(windows_system_processor_queue_length[15m])

node_memory_MemAvailable_bytes => windows_os_visible_memory_bytes
node_memory_MemTotal_bytes => windows_os_physical_memory_bytes
node_memory_Buffers_bytes => ??? 
node_memory_Cached_bytes => windows_memory_cache_bytes
node_memory_MemFree_bytes => windows_os_physical_memory_free_bytes
node_memory_Slab_bytes => ???

node_network_up => ???
node_network_receive_bytes_total => windows_net_bytes_received_total
node_network_transmit_bytes_total => windows_net_bytes_sent_total
node_network_receive_errs_total => windows_net_packets_received_errors_total
node_network_transmit_errs_total => windows_net_packets_outbound_errors_total
node_network_receive_drop_total => windows_net_packets_received_discarded_total
node_network_transmit_drop_total => windows_net_packets_outbound_discarded_total

node_disk_read_bytes_total => windows_logical_disk_read_bytes_total
node_disk_written_bytes_total => windows_logical_disk_write_bytes_total
node_disk_io_time_seconds_total => windows_logical_disk_reads_total + windows_logical_disk_writes_total
node_disk_io_time_weighted_seconds_total => ???

node_filesystem_size_bytes => windows_logical_disk_size_bytes
node_filesystem_free_bytes => windows_logical_disk_free_bytes
node_filesystem_avail_bytes => ???
node_filesystem_files => ???
node_filesystem_files_free => ???
node_filesystem_readonly => ???

node_netstat_Tcp_RetransSegs => windows_tcp_segments_retransmitted_total
node_netstat_Tcp_OutSegs => windows_tcp_segments_total
node_netstat_TcpExt_TCPSynRetrans => ???

node_vmstat_pgpgin => ???
node_vmstat_pgpgout => ???
node_vmstat_pgmajfault => ???

node_nf_conntrack_entries => ???
node_nf_conntrack_entries_limit => ???

node_timex_offset_seconds => windows_time_computed_time_offset_seconds
node_timex_sync_status => ???

node_textfile_scrape_error => 

node_boot_time_seconds => 

node_exporter_build_info => 
```

### Argument 1: Different Maintainers

Both [node-exporter](https://github.com/prometheus/node_exporter/blob/master/MAINTAINERS.md) and [windows-exporter](https://github.com/prometheus-community/windows_exporter/blob/master/MAINTAINERS.md) are maintained by completely different people.

Therefore, there are three problems:
1. To assume that every series has an equivalent is not a valid assumption today since there are series that are node-exporter exclusive.
1. Even for series that are roughly equivalent, assuming series offered by two completely different exporters will maintain parity with each other w.r.t. the semantics is a strong assumption
2. Even for series that are roughly equivalent and have the same meaning, assuming the labels offered by those series will maintain parity with each other w.r.t. what the labels are and what they mean is an extremely strong assumption.

e.g. do the following necessary recorded series hold the same meaning in windows?

```
- expr: sum((node_filesystem_size_bytes{mountpoint="/"} - node_filesystem_free_bytes{mountpoint="/"})) BY (instance)
  record: 'instance:node_filesystem_usage:sum'
```

or 

```
- expr: |-
        max(
          max(
            kube_pod_info{job="kube-state-metrics", host_ip!=""}
          ) by (node, host_ip)
          * on (host_ip) group_right (node)
          label_replace(
            (max(node_filesystem_files_free{job="node-exporter", mountpoint="/"}) by (instance)), "host_ip", "$1", "instance", "(.*):.*"
          )
        ) by (node)
  record: 'node:node_inodes_free:'
````

### Argument 2: Dashboards / Rules comes from upstream not Rancher

The upstream chart ([kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)) absorbs its dashboards from another repository [kube-prometheus](https://github.com/prometheus-operator/kube-prometheus) that we then pull in for Monitoring V2.

We cannot assume that kube-prometheus will not expose new Recording Rules (e.g. PrometheusRules) that utilize node-exporter only series.

Since those recorded series can / will also be ported into the Grafana Dashboards, we cannot assume that every single panel available in Dashboards that come from kube-prometheus are guaranteed to have a Windows equivalent that can be calculated based on windows-exporter metrics.

This results in two problems:
1. If we cannot implement a specific panel for Windows, we will have a single Node dashboard that has some panels for both Windows and Linux and some panels for only Linux, with no clear way to differentiate between the two unless we manually maintain patches to indicate this on the title of each panel. This seems like a bad UX
2. Even if we took the approach of manually maintaining patches to indicate Linux-only on the title of a panel, this would make rebasing to a new upstream to absorb new dashboards an even more painful process that can only be done by a developer with both knowledge of Monitoring and knowledge of Windows, a requirement that is met today but may not be so in the future.

v.s. if we maintained them separately, we could update Windows independently and do not need to maintain a ton of patches that need to be resolved on rebases.

### Argument 3: Time Required to Investigate

Assuming that we still want to go with this approach, coming up with valid Unified Node dashboards (including Windows metrics) will not be possible in this release.

We would need to:
- Investigate the missing metrics to see if we can write PromQL queries to calculate them, which will need to be placed in the Windows PrometheusRule recording rules similar to what we did in Monitoring V1
- If the data needed to compose those metrics is available, we would need to modify the PromQL queries used in the Grafana Dashboards to ensure that they make the right queries for both Windows and Linux for all panels that use them or use higher order series composed from them
- If the data needed to compose those metrics is not available, we would need to either modify that specific panel to be Linux-only and file an issue with windows-exporter or investigate how we can make a PR to add that metric into upstream ourselves and wait to pull it in.
