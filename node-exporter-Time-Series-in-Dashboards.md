### Time Series Collected Today

```
node_cpu_seconds_total

node_memory_MemAvailable_bytes
node_memory_MemTotal_bytes
node_memory_Buffers_bytes
node_memory_Cached_bytes
node_memory_MemFree_bytes
node_memory_Slab_bytes

node_filesystem_size_bytes
node_filesystem_free_bytes
node_filesystem_avail_bytes
node_filesystem_files
node_filesystem_files_free
node_filesystem_readonly

node_disk_read_bytes_total
node_disk_written_bytes_total
node_disk_io_time_seconds_total
node_disk_io_time_weighted_seconds_total

node_network_up
node_network_receive_bytes_total
node_network_transmit_bytes_total
node_network_receive_errs_total
node_network_transmit_errs_total
node_network_receive_drop_total
node_network_transmit_drop_total

node_netstat_Tcp_RetransSegs
node_netstat_Tcp_OutSegs
node_netstat_TcpExt_TCPSynRetrans
node_netstat_Tcp_RetransSegs

node_vmstat_pgpgin
node_vmstat_pgpgout
node_vmstat_pgmajfault

node_nf_conntrack_entries
node_nf_conntrack_entries_limit

node_timex_offset_seconds
node_timex_sync_status

node_textfile_scrape_error

node_boot_time_seconds

node_exporter_build_info
```

Not accounting for current / future differences in labels offered and the meanings behind those labels, which influence the queries that we run to actually collect metrics from either these series directly or higher-order series based on PrometheusRules

e.g. do the following necessary hole the same meaning in windows?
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