### Cluster Level

#### Graphs

Name | Resource Type | Display Resource Type | Unit | Query
---|---|---|---|---|
apiserver-request-latency | apiserver | kube-component | ms | 
apiserver-request-count | apiserver | kube-component | number |
cluster-cpu-usage | cluster | null | percent |
cluster-cpu-load | cluster | null | number |
cluster-memory-usage | cluster | null | percent |
cluster-fs-usage-percent | cluster | null | percent |
cluster-disk-io | cluster | null | bps |
cluster-network-io | cluster | null | bps |
cluster-network-packet | cluster | null | pps |
controllermanager-queue-depth | controllermanager | kube-component | number |
etcd-server-leader-sum | etcd | null | number |
etcd-server-failed-proposal | etcd | null | number |
etcd-leader-change | etcd | null | number |
etcd-grpc-client | etcd | null | bps |
etcd-db-bytes-sum | etcd | null | byte |
etcd-stream | etcd | null | number |
etcd-peer-traffic | etcd | null | bps |
etcd-raft-proposals | etcd | null | number |
etcd-rpc-rate | etcd | null | ops |
etcd-disk-operate | etcd | null | seconds |
etcd-sync-duration | etcd | null | seconds |
fluentd-input-record-number | fluentd | rancher-component | number |
fluentd-output-record-number | fluentd | rancher-component | number |
fluentd-output-errors | fluentd | rancher-component | number |
fluentd-buffer-queue-length | fluentd | rancher-component | number |
ingresscontroller-nginx-connection | ingresscontroller | kube-component | number |
ingresscontroller-request-process-time | ingresscontroller | kube-component | seconds |
node-cpu-usage | node | null | percent |
node-cpu-load | node | null | number |
node-memory-usage | node | null | percent |
node-fs-usage-percent | node | null | percent |
node-disk-io | node | null | bps |
node-network-io | node | null | bps |
node-network-packet | node | null | pps |
scheduler-e-2-e-scheduling-latency-seconds-quantile | scheduler | kube-component | seconds |
scheduler-total-preemption-attempts | scheduler | kube-component | number |
scheduler-pod-unscheduler | scheduler | kube-component | number |

#### Queries per Graph
```json
{"graph": "apiserver-request-latency", "metricName": "apiserver-request-latency-milliseconds-avg", "query": "avg(apiserver_request_latencies_sum / apiserver_request_latencies_count) by (instance) /1e+06", "legend": "[[instance]]", "description": "apiserver request latency milliseconds avg"}
{"graph": "apiserver-request-latency", "metricName": "apiserver-request-latency-milliseconds-avg-details", "query": "avg(apiserver_request_latencies_sum / apiserver_request_latencies_count) by (instance, verb) /1e+06", "legend": "[[verb]]([[instance]])", "description": "apiserver request latency milliseconds avg"}
{"graph": "apiserver-request-count", "metricName": "apiserver-request-count-sum-rate", "query": "sum(rate(apiserver_request_count[5m])) by (instance)", "legend": "[[instance]]", "description": "apiserver request count sum rate"}
{"graph": "apiserver-request-count", "metricName": "apiserver-request-count-sum-rate-details", "query": "sum(rate(apiserver_request_count[5m])) by (instance, code)", "legend": "[[code]]([[instance]])", "description": "apiserver request count sum rate"}
{"graph": "cluster-cpu-usage", "metricName": "cluster-cpu-usage-seconds-sum-rate", "query": "1 - (avg(irate(node_cpu_seconds_total{mode="idle"}[5m])))", "legend": "CPU usage", "description": "cluster cpu usage seconds sum rate"}
{"graph": "cluster-cpu-usage", "metricName": "cluster-cpu-usage-seconds-sum-rate-details", "query": "1 - (avg(irate(node_cpu_seconds_total{mode="idle"}[5m])) by (instance))", "legend": "[[instance]]", "description": "cluster cpu usage seconds sum rate"}
{"graph": "cluster-cpu-load", "metricName": "cluster-cpu-load-5", "query": "sum(node_load5) by (instance)", "legend": "Load5([[instance]])", "description": "cluster cpu load 5"}
{"graph": "cluster-cpu-load", "metricName": "cluster-cpu-load-1", "query": "sum(node_load1) by (instance)", "legend": "Load1([[instance]])", "description": "cluster cpu load 1"}
{"graph": "cluster-cpu-load", "metricName": "cluster-cpu-load-15", "query": "sum(node_load15) by (instance)", "legend": "Load15([[instance]])", "description": "cluster cpu load 15"}
{"graph": "cluster-cpu-load", "metricName": "cluster-cpu-load-5-details", "query": "sum(node_load5) by (instance)", "legend": "Load5([[instance]])", "description": "cluster cpu load 5"}
{"graph": "cluster-cpu-load", "metricName": "cluster-cpu-load-1-details", "query": "sum(node_load1) by (instance)", "legend": "Load1([[instance]])", "description": "cluster cpu load 1"}
{"graph": "cluster-cpu-load", "metricName": "cluster-cpu-load-15-details", "query": "sum(node_load15) by (instance)", "legend": "Load15([[instance]])", "description": "cluster cpu load 15"}
{"graph": "cluster-memory-usage", "metricName": "cluster-memory-usage-percent", "query": "1 - sum(node_memory_MemAvailable_bytes) / sum(node_memory_MemTotal_bytes)", "legend": "Memory usage", "description": "cluster memory usage percent"}
{"graph": "cluster-memory-usage", "metricName": "cluster-memory-usage-percent-details", "query": "1 - sum(node_memory_MemAvailable_bytes) by (instance) / sum(node_memory_MemTotal_bytes) by (instance)", "legend": "[[instance]]", "description": "cluster memory usage percent"}
{"graph": "cluster-fs-usage-percent", "metricName": "cluster-fs-usage-percent", "query": "(sum(node_filesystem_size_bytes{device!~"rootfs|HarddiskVolume.+"}) - sum(node_filesystem_free_bytes{device!~"rootfs|HarddiskVolume.+"}) ) / sum(node_filesystem_size_bytes{device!~"rootfs|HarddiskVolume.+"})", "legend": "Disk usage", "description": "cluster fs usage percent"}
{"graph": "cluster-fs-usage-percent", "metricName": "cluster-fs-usage-percent-details", "query": "(sum(node_filesystem_size_bytes{device!~"rootfs|HarddiskVolume.+"}) by (instance) - sum(node_filesystem_free_bytes{device!~"rootfs|HarddiskVolume.+"}) by (instance)) / sum(node_filesystem_size_bytes{device!~"rootfs|HarddiskVolume.+"}) by (instance)", "legend": "[[instance]]", "description": "cluster fs usage percent"}
{"graph": "cluster-disk-io", "metricName": "cluster-disk-io-reads-bytes-sum-rate", "query": "sum(rate(node_disk_read_bytes_total[5m]))", "legend": "Read", "description": "cluster disk io reads bytes sum rate"}
{"graph": "cluster-disk-io", "metricName": "cluster-disk-io-writes-bytes-sum-rate", "query": "sum(rate(node_disk_written_bytes_total[5m]))", "legend": "Write", "description": "cluster disk io writes bytes sum rate"}
{"graph": "cluster-disk-io", "metricName": "cluster-disk-io-reads-bytes-sum-rate-details", "query": "sum(rate(node_disk_read_bytes_total[5m])) by (instance)", "legend": "Read([[instance]])", "description": "cluster disk io reads bytes sum rate"}
{"graph": "cluster-disk-io", "metricName": "cluster-disk-io-writes-bytes-sum-rate-details", "query": "sum(rate(node_disk_written_bytes_total[5m])) by (instance)", "legend": "Write([[instance]])", "description": "cluster disk io writes bytes sum rate"}
{"graph": "cluster-network-io", "metricName": "cluster-network-transmit-bytes-sum", "query": "sum(rate(node_network_transmit_bytes_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m]))", "legend": "Transmit", "description": "cluster network transmit bytes sum rate"}
{"graph": "cluster-network-io", "metricName": "cluster-network-receive-bytes-sum", "query": "sum(rate(node_network_receive_bytes_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m]))", "legend": "Receive", "description": "cluster network receive bytes sum rate"}
{"graph": "cluster-network-io", "metricName": "cluster-network-transmit-bytes-sum-details", "query": "sum(rate(node_network_transmit_bytes_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) by (instance)", "legend": "Transmit([[instance]])", "description": "cluster network transmit bytes sum rate"}
{"graph": "cluster-network-io", "metricName": "cluster-network-receive-bytes-sum-details", "query": "sum(rate(node_network_receive_bytes_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) by (instance)", "legend": "Receive([[instance]])", "description": "cluster network receive bytes sum rate"}
{"graph": "cluster-network-packet", "metricName": "cluster-network-receive-errors-sum", "query": "sum(rate(node_network_receive_errs_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m]))", "legend": "Receive errors", "description": "cluster network receive errors sum"}
{"graph": "cluster-network-packet", "metricName": "cluster-network-receive-packets-sum", "query": "sum(rate(node_network_receive_packets_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m]))", "legend": "Receive packets", "description": "cluster network receive packets sum"}
{"graph": "cluster-network-packet", "metricName": "cluster-network-transmit-errors-sum", "query": "sum(rate(node_network_transmit_errs_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m]))", "legend": "Transmit errors", "description": "cluster network transmit errors sum"}
{"graph": "cluster-network-packet", "metricName": "cluster-network-receive-packets-dropped-sum", "query": "sum(rate(node_network_receive_drop_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m]))", "legend": "Receive dropped", "description": "cluster network receive packets dropped sum"}
{"graph": "cluster-network-packet", "metricName": "cluster-network-transmit-packets-dropped-sum", "query": "sum(rate(node_network_transmit_drop_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m]))", "legend": "Transmit dropped", "description": "cluster network transmit packets dropped sum"}
{"graph": "cluster-network-packet", "metricName": "cluster-network-transmit-packets-sum", "query": "sum(rate(node_network_transmit_packets_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m]))", "legend": "Transmit packets", "description": "cluster network transmit packets sum"}
{"graph": "cluster-network-packet", "metricName": "cluster-network-receive-errors-sum-details", "query": "sum(rate(node_network_receive_errs_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) by (instance)", "legend": "Receive errors([[instance]])", "description": "cluster network receive errors sum"}
{"graph": "cluster-network-packet", "metricName": "cluster-network-receive-packets-sum-details", "query": "sum(rate(node_network_receive_packets_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) by (instance)", "legend": "Receive packets([[instance]])", "description": "cluster network receive packets sum"}
{"graph": "cluster-network-packet", "metricName": "cluster-network-transmit-errors-sum-details", "query": "sum(rate(node_network_transmit_errs_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) by (instance)", "legend": "Transmit errors([[instance]])", "description": "cluster network transmit errors sum"}
{"graph": "cluster-network-packet", "metricName": "cluster-network-receive-packets-dropped-sum-details", "query": "sum(rate(node_network_receive_drop_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) by (instance)", "legend": "Receive dropped([[instance]])", "description": "cluster network receive packets dropped sum"}
{"graph": "cluster-network-packet", "metricName": "cluster-network-transmit-packets-dropped-sum-details", "query": "sum(rate(node_network_transmit_drop_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) by (instance)", "legend": "Transmit dropped([[instance]])", "description": "cluster network transmit packets dropped sum"}
{"graph": "cluster-network-packet", "metricName": "cluster-network-transmit-packets-sum-details", "query": "sum(rate(node_network_transmit_packets_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) by (instance)", "legend": "Transmit packets([[instance]])", "description": "cluster network transmit packets sum"}
{"graph": "controllermanager-queue-depth", "metricName": "controllermanager-volumes-depth", "query": "sum(volumes_depth)", "legend": "Volumes depth", "description": "controllermanager volumes depth"}
{"graph": "controllermanager-queue-depth", "metricName": "controllermanager-deployment-depth", "query": "sum(deployment_depth)", "legend": "Deployment depth", "description": "controllermanager deployment adds"}
{"graph": "controllermanager-queue-depth", "metricName": "controllermanager-replicaset-depth", "query": "sum(replicaset_depth)", "legend": "Replicaset depth", "description": "controllermanager replicaset depth"}
{"graph": "controllermanager-queue-depth", "metricName": "controllermanager-service-depth", "query": "sum(service_depth)", "legend": "Service depth", "description": "controllermanager service depth"}
{"graph": "controllermanager-queue-depth", "metricName": "controllermanager-serviceaccount-depth", "query": "sum(serviceaccount_depth)", "legend": "Serviceaccount depth", "description": "controllermanager serviceaccount depth"}
{"graph": "controllermanager-queue-depth", "metricName": "controllermanager-endpoint-depth", "query": "sum(endpoint_depth)", "legend": "Endpoint depth", "description": "controllermanager endpoint depth"}
{"graph": "controllermanager-queue-depth", "metricName": "controllermanager-daemonset-depth", "query": "sum(daemonset_depth)", "legend": "Daemonset depth", "description": "controllermanager daemonset depth"}
{"graph": "controllermanager-queue-depth", "metricName": "controllermanager-deployment-depth", "query": "sum(deployment_depth)", "legend": "Deployment depth", "description": "controllermanager deployment depth"}
{"graph": "controllermanager-queue-depth", "metricName": "controllermanager-statefulset-depth", "query": "sum(statefulset_depth)", "legend": "Statefulset depth", "description": "controllermanager statefulset adds"}
{"graph": "controllermanager-queue-depth", "metricName": "controllermanager-replicationmanager-depth", "query": "sum(replicationmanager_depth)", "legend": "ReplicationManager depth", "description": "controllermanager replicationmanager adds"}
{"graph": "controllermanager-queue-depth", "metricName": "controllermanager-deployment-depth-details", "query": "sum(deployment_depth) by (instance)", "legend": "Deployment depth([[instance]])", "description": "controllermanager deployment adds"}
{"graph": "controllermanager-queue-depth", "metricName": "controllermanager-volumes-depth-details", "query": "sum(volumes_depth) by (instance)", "legend": "Volumes depth([[instance]])", "description": "controllermanager volumes depth"}
{"graph": "controllermanager-queue-depth", "metricName": "controllermanager-replicaset-depth-details", "query": "sum(replicaset_depth) by (instance)", "legend": "Replicaset depth([[instance]])", "description": "controllermanager replicaset depth"}
{"graph": "controllermanager-queue-depth", "metricName": "controllermanager-service-depth-details", "query": "sum(service_depth) by (instance)", "legend": "Service depth([[instance]])", "description": "controllermanager service depth"}
{"graph": "controllermanager-queue-depth", "metricName": "controllermanager-serviceaccount-depth-details", "query": "sum(serviceaccount_depth) by (instance)", "legend": "Serviceaccount depth([[instance]])", "description": "controllermanager serviceaccount depth"}
{"graph": "controllermanager-queue-depth", "metricName": "controllermanager-endpoint-depth-details", "query": "sum(endpoint_depth) by (instance)", "legend": "Endpoint depth([[instance]])", "description": "controllermanager endpoint depth"}
{"graph": "controllermanager-queue-depth", "metricName": "controllermanager-daemonset-depth-details", "query": "sum(daemonset_depth) by (instance)", "legend": "Daemonset depth([[instance]])", "description": "controllermanager daemonset depth"}
{"graph": "controllermanager-queue-depth", "metricName": "controllermanager-deployment-depth-details", "query": "sum(deployment_depth) by (instance)", "legend": "Deployment depth([[instance]])", "description": "controllermanager deployment depth"}
{"graph": "controllermanager-queue-depth", "metricName": "controllermanager-statefulset-depth-details", "query": "sum(statefulset_depth) by (instance)", "legend": "Statefulset depth([[instance]])", "description": "controllermanager statefulset adds"}
{"graph": "controllermanager-queue-depth", "metricName": "controllermanager-replicationmanager-depth-details", "query": "sum(replicationmanager_depth) by (instance)", "legend": "ReplicationManager depth([[instance]])", "description": "controllermanager replicationmanager adds"}
{"graph": "etcd-server-leader-sum", "metricName": "etcd-server-leader-sum", "query": "max(etcd_server_has_leader)", "legend": "Has leader", "description": "etcd server leader sum"}
{"graph": "etcd-server-leader-sum", "metricName": "etcd-server-leader-sum-details", "query": "max(etcd_server_has_leader)", "legend": "Has leader", "description": "etcd server leader sum"}
{"graph": "etcd-server-failed-proposal", "metricName": "etcd-server-failed-proposal", "query": "sum(etcd_server_proposals_failed_total)", "legend": "Failed proposal", "description": "etcd Server failed proposal"}
{"graph": "etcd-server-failed-proposal", "metricName": "etcd-server-failed-proposal-details", "query": "sum(etcd_server_proposals_failed_total)", "legend": "Failed proposal", "description": "etcd Server failed proposal"}
{"graph": "etcd-leader-change", "metricName": "etcd-server-leader-changes-seen-sum-increase", "query": "max(etcd_server_leader_changes_seen_total)", "legend": "Number of leader changes per hour", "description": "etcd server leader changes seen sum increase"}
{"graph": "etcd-leader-change", "metricName": "etcd-server-leader-changes-seen-sum-increase-details", "query": "max(etcd_server_leader_changes_seen_total)", "legend": "Number of leader changes per hour", "description": "etcd server leader changes seen sum increase"}
{"graph": "etcd-grpc-client", "metricName": "etcd-grpc-client-receive-bytes-sum-rate", "query": "sum(rate(etcd_network_client_grpc_received_bytes_total[5m]))", "legend": "Client traffic in", "description": "etcd grpc client receive bytes sum rate"}
{"graph": "etcd-grpc-client", "metricName": "etcd-grpc-client-transmit-bytes-sum-rate", "query": "sum(rate(etcd_network_client_grpc_sent_bytes_total[5m]))", "legend": "Client traffic out", "description": "etcd grpc client transmit bytes sum rate"}
{"graph": "etcd-grpc-client", "metricName": "etcd-grpc-client-receive-bytes-sum-rate-details", "query": "sum(rate(etcd_network_client_grpc_received_bytes_total[5m])) by (instance)", "legend": "Client traffic in([[instance]])", "description": "etcd grpc client receive bytes sum rate"}
{"graph": "etcd-grpc-client", "metricName": "etcd-grpc-client-transmit-bytes-sum-rate-details", "query": "sum(rate(etcd_network_client_grpc_sent_bytes_total[5m])) by (instance)", "legend": "Client traffic out([[instance]])", "description": "etcd grpc client transmit bytes sum rate"}
{"graph": "etcd-db-bytes-sum", "metricName": "etcd-db-bytes-sum", "query": "sum(etcd_debugging_mvcc_db_total_size_in_bytes)", "legend": "DB size", "description": "etcd db bytes sum"}
{"graph": "etcd-db-bytes-sum", "metricName": "etcd-db-bytes-sum-details", "query": "sum(etcd_debugging_mvcc_db_total_size_in_bytes) by (instance)", "legend": "DB size([[instance]])", "description": "etcd db bytes sum"}
{"graph": "etcd-stream", "metricName": "etcd-active-watch-stream", "query": "sum(grpc_server_started_total{grpc_service="etcdserverpb.Watch",grpc_type="bidi_stream"}) - sum(grpc_server_handled_total{grpc_service="etcdserverpb.Watch",grpc_type="bidi_stream"})", "legend": "Watch streams", "description": "Etcd watch stream"}
{"graph": "etcd-stream", "metricName": "etcd-lease-watch-stream", "query": "sum(grpc_server_started_total{grpc_service="etcdserverpb.Lease",grpc_type="bidi_stream"}) - sum(grpc_server_handled_total{grpc_service="etcdserverpb.Lease",grpc_type="bidi_stream"})", "legend": "Lease watch stream", "description": "Etcd lease stream"}
{"graph": "etcd-stream", "metricName": "etcd-active-watch-stream-details", "query": "sum(grpc_server_started_total{grpc_service="etcdserverpb.Watch",grpc_type="bidi_stream"}) by (instance) - sum(grpc_server_handled_total{grpc_service="etcdserverpb.Watch",grpc_type="bidi_stream"}) by (instance)", "legend": "Watch streams([[instance]])", "description": "Etcd watch stream"}
{"graph": "etcd-stream", "metricName": "etcd-lease-watch-stream-details", "query": "sum(grpc_server_started_total{grpc_service="etcdserverpb.Lease",grpc_type="bidi_stream"}) by (instance) - sum(grpc_server_handled_total{grpc_service="etcdserverpb.Lease",grpc_type="bidi_stream"}) by (instance)", "legend": "Lease watch stream([[instance]])", "description": "Etcd lease stream"}
{"graph": "etcd-peer-traffic", "metricName": "etcd-peer-traffic-in", "query": "sum(rate(etcd_network_peer_received_bytes_total[5m]))", "legend": "Traffic in"", "description": "Etcd peer traffic in"}
{"graph": "etcd-peer-traffic", "metricName": "etcd-peer-traffic-out", "query": "sum(rate(etcd_network_peer_sent_bytes_total[5m]))", "legend": "Traffic out"", "description": "Etcd peer traffic out"}
{"graph": "etcd-peer-traffic", "metricName": "etcd-peer-traffic-in-details", "query": "sum(rate(etcd_network_peer_received_bytes_total[5m])) by (instance)", "legend": "Traffic in([[instance]])", "description": "Etcd peer traffic in"}
{"graph": "etcd-peer-traffic", "metricName": "etcd-peer-traffic-out-details", "query": "sum(rate(etcd_network_peer_sent_bytes_total[5m])) by (instance)", "legend": "Traffic out([[instance]])", "description": "Etcd peer traffic out"}
{"graph": "etcd-raft-proposals", "metricName": "etcd-server-proposals-committed-sum-increase", "query": "sum(rate(etcd_server_proposals_committed_total[5m]))", "legend": "Proposal commit rate", "description": "etcd server proposals committed sum increase"}
{"graph": "etcd-raft-proposals", "metricName": "etcd-server-proposals-applied-sum-increase", "query": "sum(rate(etcd_server_proposals_applied_total[5m]))", "legend": "Proposal applied", "description": "etcd server proposals applied sum increase"}
{"graph": "etcd-raft-proposals", "metricName": "etcd-server-proposals-failed-sum-increase", "query": "sum(rate(etcd_server_proposals_failed_total[5m]))", "legend": "Proposal failed", "description": "etcd server proposals failed sum increase"}
{"graph": "etcd-raft-proposals", "metricName": "etcd-server-proposals-pending-sum-increase", "query": "sum(etcd_server_proposals_pending)", "legend": "Proposal pending", "description": "etcd server proposals pending sum increase"}
{"graph": "etcd-raft-proposals", "metricName": "etcd-server-proposals-committed-sum-increase-details", "query": "sum(rate(etcd_server_proposals_committed_total[5m])) by (instance)", "legend": "Proposal commit rate([[instance]])", "description": "etcd server proposals committed sum increase"}
{"graph": "etcd-raft-proposals", "metricName": "etcd-server-proposals-applied-sum-increase-details", "query": "sum(rate(etcd_server_proposals_applied_total[5m])) by (instance)", "legend": "Proposal applied([[instance]])", "description": "etcd server proposals applied sum increase"}
{"graph": "etcd-raft-proposals", "metricName": "etcd-server-proposals-failed-sum-increase-details", "query": "sum(rate(etcd_server_proposals_failed_total[5m])) by (instance)", "legend": "Proposal failed([[instance]])", "description": "etcd server proposals failed sum increase"}
{"graph": "etcd-raft-proposals", "metricName": "etcd-server-proposals-pending-sum-increase-details", "query": "sum(etcd_server_proposals_pending) by (instance)", "legend": "Proposal pending([[instance]])", "description": "etcd server proposals pending sum increase"}
{"graph": "etcd-rpc-rate", "metricName": "etcd-rpc-rate", "query": "sum(rate(grpc_server_started_total{grpc_type="unary"}[5m]))", "legend": "RPC rate", "description": "rpc-rate"}
{"graph": "etcd-rpc-rate", "metricName": "etcd-rpc-rate-failed", "query": "sum(rate(grpc_server_handled_total{grpc_type="unary",grpc_code!="OK"}[5m]))", "legend": "Rpc failed rate", "description": "rpc-rate"}
{"graph": "etcd-rpc-rate", "metricName": "etcd-rpc-rate-details", "query": "sum(rate(grpc_server_started_total{grpc_type="unary"}[5m])) by (instance)", "legend": "Rpc rate([[instance]])", "description": "rpc-rate"}
{"graph": "etcd-rpc-rate", "metricName": "etcd-rpc-rate-failed-details", "query": "sum(rate(grpc_server_handled_total{grpc_type="unary",grpc_code!="OK"}[5m])) by (instance)", "legend": "Rpc failed rate([[instance]])", "description": "rpc-rate"}
{"graph": "etcd-disk-operate", "metricName": "etcd-latency-distributions-of-commit-called-by-backend", "query": "sum(rate(etcd_disk_backend_commit_duration_seconds_sum[1m]))", "legend": "Commit latency called by backend", "description": "The latency distributions of commit called by backend"}
{"graph": "etcd-disk-operate", "metricName": "etcd-latency-distributions-of-fsync-called-by-wal", "query": "sum(rate(etcd_disk_wal_fsync_duration_seconds_sum[1m]))", "legend": "Fsync latency called by wal", "description": "The latency distributions of fsync called by wal"}
{"graph": "etcd-disk-operate", "metricName": "etcd-latency-distributions-of-commit-called-by-backend-details", "query": "sum(rate(etcd_disk_backend_commit_duration_seconds_sum[1m])) by (instance)", "legend": "Commit latency called by backend([[instance]])", "description": "The latency distributions of commit called by backend"}
{"graph": "etcd-disk-operate", "metricName": "etcd-latency-distributions-of-fsync-called-by-wal-details", "query": "sum(rate(etcd_disk_wal_fsync_duration_seconds_sum[1m])) by (instance)", "legend": "Fsync latency called by wal([[instance]])", "description": "The latency distributions of fsync called by wal"}
{"graph": "etcd-sync-duration", "metricName": "etcd-disk-wal-fsync-duration-seconds-sum-quantile", "query": "sum(histogram_quantile(0.99, sum(rate(etcd_disk_wal_fsync_duration_seconds_bucket[5m])) by (instance, le)))", "legend": "WAL fsync", "description": "etcd disk wal fsync duration seconds sum quantile"}
{"graph": "etcd-sync-duration", "metricName": "etcd-disk-commit-duration-seconds-sum-quantile", "query": "sum(histogram_quantile(0.99, sum(rate(etcd_disk_backend_commit_duration_seconds_bucket[5m])) by (instance, le)))", "legend": "DB fsync", "description": "etcd disk commit duration seconds sum quantile"}
{"graph": "etcd-sync-duration", "metricName": "etcd-disk-wal-fsync-duration-seconds-sum-quantile-details", "query": "histogram_quantile(0.99, sum(rate(etcd_disk_wal_fsync_duration_seconds_bucket[5m])) by (instance, le))", "legend": "WAL fsync([[instance]])", "description": "etcd disk wal fsync duration seconds sum quantile"}
{"graph": "etcd-sync-duration", "metricName": "etcd-disk-commit-duration-seconds-sum-quantile-details", "query": "histogram_quantile(0.99, sum(rate(etcd_disk_backend_commit_duration_seconds_bucket[5m])) by (instance, le))", "legend": "DB fsync([[instance]])", "description": "etcd disk commit duration seconds sum quantile"}
{"graph": "fluentd-input-record-number", "metricName": "input-record-number", "query": "sum(rate(fluentd_input_status_num_records_total[5m]))", "legend": "Input record number", "description": "Fluentd input status num records total"}
{"graph": "fluentd-input-record-number", "metricName": "input-record-number-details", "query": "sum(rate(fluentd_input_status_num_records_total[5m])) by (instance)", "legend": "Input record number([[instance]])", "description": "Fluentd input status num records total"}
{"graph": "fluentd-output-record-number", "metricName": "output-record-number", "query": "sum(rate(fluentd_output_status_num_records_total[5m]))", "legend": "Output record number", "description": "Fluentd output status num records total"}
{"graph": "fluentd-output-record-number", "metricName": "output-record-number-details", "query": "sum(rate(fluentd_output_status_num_records_total[5m])) by (instance)", "legend": "Output record number([[instance]])", "description": "Fluentd output status num records total"}
{"graph": "fluentd-output-errors", "metricName": "output-errors", "query": "sum(rate(fluentd_output_status_num_errors[5m]))", "legend": "Plugin Output errors", "description": "Fluentd output errors number"}
{"graph": "fluentd-output-errors", "metricName": "output-errors-details", "query": "sum(rate(fluentd_output_status_num_errors[5m])) by (type)", "legend": "Plugin([[type]])", "description": "Fluentd output errors number"}
{"graph": "fluentd-buffer-queue-length", "metricName": "buffer-queue-length", "query": "sum(rate(fluentd_output_status_buffer_queue_length[5m]))", "legend": "Buffer queue", "description": "Fluentd Buffer queue length"}
{"graph": "fluentd-buffer-queue-length", "metricName": "buffer-queue-length-details", "query": "sum(rate(fluentd_output_status_buffer_queue_length[5m])) by (instance)", "legend": "[[instance]]", "description": "Fluentd Buffer queue length"}
{"graph": "ingresscontroller-nginx-connection", "metricName": "ingresscontroller-nginx-connection-reading", "query": "sum(nginx_ingress_controller_nginx_process_connections{state="reading"})", "legend": "Reading", "description": "ingresscontroller nginx connection reading"}
{"graph": "ingresscontroller-nginx-connection", "metricName": "ingresscontroller-nginx-connection-waiting", "query": "sum(nginx_ingress_controller_nginx_process_connections{state="waiting"})", "legend": "Waiting", "description": "ingresscontroller nginx connection waiting"}
{"graph": "ingresscontroller-nginx-connection", "metricName": "ingresscontroller-nginx-connection-writing", "query": "sum(nginx_ingress_controller_nginx_process_connections{state="writing"})", "legend": "Writing", "description": "ingresscontroller nginx connection writing"}
{"graph": "ingresscontroller-nginx-connection", "metricName": "ingresscontroller-nginx-connection-accepted", "query": "sum(ceil(increase(nginx_ingress_controller_nginx_process_connections_total{state="accepted"}[5m])))", "legend": "Accepted", "description": "ingresscontroller nginx connection accepted"}
{"graph": "ingresscontroller-nginx-connection", "metricName": "ingresscontroller-nginx-connection-active", "query": "sum(ceil(increase(nginx_ingress_controller_nginx_process_connections_total{state="active"}[5m])))", "legend": "Active", "description": "ingresscontroller nginx connection active"}
{"graph": "ingresscontroller-nginx-connection", "metricName": "ingresscontroller-nginx-connection-handled", "query": "sum(ceil(increase(nginx_ingress_controller_nginx_process_connections_total{state="handled"}[5m])))", "legend": "Handled", "description": "ingresscontroller nginx connection handled"}
{"graph": "ingresscontroller-nginx-connection", "metricName": "ingresscontroller-nginx-connection-reading-details", "query": "sum(nginx_ingress_controller_nginx_process_connections{state="reading"}) by (instance)", "legend": "Reading([[instance]])", "description": "ingresscontroller nginx connection reading"}
{"graph": "ingresscontroller-nginx-connection", "metricName": "ingresscontroller-nginx-connection-waiting-details", "query": "sum(nginx_ingress_controller_nginx_process_connections{state="waiting"}) by (instance)", "legend": "Waiting([[instance]])", "description": "ingresscontroller nginx connection waiting"}
{"graph": "ingresscontroller-nginx-connection", "metricName": "ingresscontroller-nginx-connection-writing-details", "query": "sum(nginx_ingress_controller_nginx_process_connections{state="writing"}) by (instance)", "legend": "Writing([[instance]])", "description": "ingresscontroller nginx connection writing"}
{"graph": "ingresscontroller-nginx-connection", "metricName": "ingresscontroller-nginx-connection-accepted-details", "query": "sum(ceil(increase(nginx_ingress_controller_nginx_process_connections_total{state="accepted"}[5m]))) by (instance)", "legend": "Accepted([[instance]])", "description": "ingresscontroller nginx connection accepted"}
{"graph": "ingresscontroller-nginx-connection", "metricName": "ingresscontroller-nginx-connection-active-details", "query": "sum(ceil(increase(nginx_ingress_controller_nginx_process_connections_total{state="active"}[5m]))) by (instance)", "legend": "Active([[instance]])", "description": "ingresscontroller nginx connection active"}
{"graph": "ingresscontroller-nginx-connection", "metricName": "ingresscontroller-nginx-connection-handled-details", "query": "sum(ceil(increase(nginx_ingress_controller_nginx_process_connections_total{state="handled"}[5m]))) by (instance)", "legend": "Handled([[instance]])", "description": "ingresscontroller nginx connection handled"}
{"graph": "ingresscontroller-request-process-time", "metricName": "ingresscontroller-nginx-process-seconds-by-host", "query": "topk(10, histogram_quantile(0.95,sum by (le, host)(rate(nginx_ingress_controller_request_duration_seconds_bucket{host!="_"}[5m]))))", "legend": "Request duration(host:[[host]])", "description": "top 10 ingresscontroller nginx request duration by host"}
{"graph": "ingresscontroller-request-process-time", "metricName": "ingresscontroller-nginx-process-seconds-by-host-details", "query": "topk(10, histogram_quantile(0.95,sum by (le, host, path)(rate(nginx_ingress_controller_request_duration_seconds_bucket{host!="_"}[5m]))))", "legend": "Request duration(host:[[host]] path:[[path]])", "description": "top 10 ingresscontroller nginx request duration by path"}
{"graph": "node-cpu-usage", "metricName": "node-cpu-usage-seconds-sum-rate", "query": "1 - (avg(irate(node_cpu_seconds_total{mode="idle", instance=~"$instance"}[5m])) by (instance))", "legend": "CPU", "description": "node cpu usage seconds sum rate"}
{"graph": "node-cpu-usage", "metricName": "node-cpu-usage-seconds-sum-rate-details", "query": "avg(irate(node_cpu_seconds_total{mode!="idle", instance=~"$instance"}[5m]))by (mode)", "legend": "[[mode]]", "description": "node cpu usage seconds sum rate"}
{"graph": "node-cpu-load", "metricName": "node-cpu-load-1", "query": "sum(node_load1{instance=~"$instance"})", "legend": "Load1", "description": "node cpu load 1"}
{"graph": "node-cpu-load", "metricName": "node-cpu-load-15", "query": "sum(node_load15{instance=~"$instance"})", "legend": "Load15", "description": "node cpu load 15"}
{"graph": "node-cpu-load", "metricName": "node-cpu-load-5", "query": "sum(node_load5{instance=~"$instance"})", "legend": "Load5", "description": "node cpu load 5"}
{"graph": "node-cpu-load", "metricName": "node-cpu-load-1-details", "query": "sum(node_load1{instance=~"$instance"})", "legend": "Load1", "description": "node cpu load 1"}
{"graph": "node-cpu-load", "metricName": "node-cpu-load-15-details", "query": "sum(node_load15{instance=~"$instance"})", "legend": "Load15", "description": "node cpu load 15"}
{"graph": "node-cpu-load", "metricName": "node-cpu-load-5-details", "query": "sum(node_load5{instance=~"$instance"})", "legend": "Load5", "description": "node cpu load 5"}
{"graph": "node-memory-usage", "metricName": "node-memory-usage-percent", "query": "1 - sum(node_memory_MemAvailable_bytes{instance=~"$instance"}) / sum(node_memory_MemTotal_bytes{instance=~"$instance"})", "legend": "Memory usage", "description": "node memory usage percent"}
{"graph": "node-memory-usage", "metricName": "node-memory-usage-percent-details", "query": "1 - sum(node_memory_MemAvailable_bytes{instance=~"$instance"}) / sum(node_memory_MemTotal_bytes{instance=~"$instance"})", "legend": "Memory usage", "description": "node memory usage percent"}
{"graph": "node-fs-usage-percent", "metricName": "node-fs-usage-percent", "query": "(sum(node_filesystem_size_bytes{device!~"rootfs|HarddiskVolume.+",instance=~"$instance"}) - sum(node_filesystem_free_bytes{device!~"rootfs|HarddiskVolume.+",instance=~"$instance"}) ) / sum(node_filesystem_size_bytes{device!~"rootfs|HarddiskVolume.+",instance=~"$instance"})", "legend": "Disk usage", "description": "node fs usage percent"}
{"graph": "node-fs-usage-percent", "metricName": "node-fs-usage-percent-details", "query": "(sum(node_filesystem_size_bytes{device!~"rootfs|HarddiskVolume.+",instance=~"$instance"}) by (device) - sum(node_filesystem_free_bytes{device!~"rootfs|HarddiskVolume.+",instance=~"$instance"}) by (device)) / sum(node_filesystem_size_bytes{device!~"rootfs|HarddiskVolume.+",instance=~"$instance"}) by (device)", "legend": "[[device]]", "description": "node fs usage percent"}
{"graph": "node-disk-io", "metricName": "node-disk-io-writes-bytes-sum-rate", "query": "sum(rate(node_disk_written_bytes_total{instance=~"$instance", device!~"HarddiskVolume.+"}[5m]))", "legend": "Write", "description": "node disk io writes bytes sum rate"}
{"graph": "node-disk-io", "metricName": "node-disk-io-reads-bytes-sum-rate", "query": "sum(rate(node_disk_read_bytes_total{instance=~"$instance", device!~"HarddiskVolume.+"}[5m]))", "legend": "Read", "description": "node disk io reads bytes sum rate"}
{"graph": "node-disk-io", "metricName": "node-disk-io-writes-bytes-sum-rate-details", "query": "sum(rate(node_disk_written_bytes_total{instance=~"$instance", device!~"HarddiskVolume.+"}[5m])) by (device)", "legend": "Write([[device]])", "description": "node disk io writes bytes sum rate"}
{"graph": "node-disk-io", "metricName": "node-disk-io-reads-bytes-sum-rate-details", "query": "sum(rate(node_disk_read_bytes_total{instance=~"$instance", device!~"HarddiskVolume.+"}[5m])) by (device)", "legend": "Read([[device]])", "description": "node disk io reads bytes sum rate"}
{"graph": "node-network-io", "metricName": "node-network-transmit-bytes-sum-rate", "query": "sum(rate(node_network_transmit_bytes_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m]))", "legend": "Transmit", "description": "node network transmit bytes sum rate"}
{"graph": "node-network-io", "metricName": "node-network-receive-bytes-sum-rate", "query": "sum(rate(node_network_receive_bytes_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m]))", "legend": "Receive", "description": "node network receive bytes sum rate"}
{"graph": "node-network-io", "metricName": "node-network-transmit-bytes-sum-rate-details", "query": "sum(rate(node_network_transmit_bytes_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) by (device)", "legend": "Transmit([[device]])", "description": "node network transmit bytes sum rate"}
{"graph": "node-network-io", "metricName": "node-network-receive-bytes-sum-rate-details", "query": "sum(rate(node_network_receive_bytes_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) by (device)", "legend": "Receive([[device]])", "description": "node network receive bytes sum rate"}
{"graph": "node-network-packet", "metricName": "node-network-receive-packets-dropped-sum-rate", "query": "sum(rate(node_network_receive_drop_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m]))", "legend": "Receive packets", "description": "node network receive packets dropped sum rate"}
{"graph": "node-network-packet", "metricName": "node-network-transmit-packets-sum-rate", "query": "sum(rate(node_network_transmit_packets_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m]))", "legend": "Transmit packets", "description": "node network transmit packets sum rate"}
{"graph": "node-network-packet", "metricName": "node-network-receive-packets-sum-rate", "query": "sum(rate(node_network_receive_packets_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m]))", "legend": "Receive packets", "description": "node network receive packets sum rate"}
{"graph": "node-network-packet", "metricName": "node-network-transmit-errors-sum-rate", "query": "sum(rate(node_network_transmit_errs_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m]))", "legend": "Transmit errors", "description": "node network transmit errors sum rate"}
{"graph": "node-network-packet", "metricName": "node-network-receive-errors-sum-rate", "query": "sum(rate(node_network_receive_errs_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m]))", "legend": "Receive packets", "description": "node network receive errors sum rate"}
{"graph": "node-network-packet", "metricName": "node-network-transmit-packets-dropped-sum-rate", "query": "sum(rate(node_network_transmit_drop_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m]))", "legend": "Transmit dropped", "description": "node network transmit packets dropped sum rate"}
{"graph": "node-network-packet", "metricName": "node-network-receive-packets-dropped-sum-rate-details", "query": "sum(rate(node_network_receive_drop_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) by (device)", "legend": "Receive packets([[device]])", "description": "node network receive packets dropped sum rate"}
{"graph": "node-network-packet", "metricName": "node-network-transmit-packets-sum-rate-details", "query": "sum(rate(node_network_transmit_packets_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) by (device)", "legend": "Transmit packets([[device]])", "description": "node network transmit packets sum rate"}
{"graph": "node-network-packet", "metricName": "node-network-receive-packets-sum-rate-details", "query": "sum(rate(node_network_receive_packets_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) by (device)", "legend": "Receive packets([[device]])", "description": "node network receive packets sum rate"}
{"graph": "node-network-packet", "metricName": "node-network-transmit-errors-sum-rate-details", "query": "sum(rate(node_network_transmit_errs_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) by (device)", "legend": "Transmit errors([[device]])", "description": "node network transmit errors sum rate"}
{"graph": "node-network-packet", "metricName": "node-network-receive-errors-sum-rate-details", "query": "sum(rate(node_network_receive_errs_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) by (device)", "legend": "Receive packets([[device]])", "description": "node network receive errors sum rate"}
{"graph": "node-network-packet", "metricName": "node-network-transmit-packets-dropped-sum-rate-details", "query": "sum(rate(node_network_transmit_drop_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) by (device)", "legend": "Transmit dropped([[device]])", "description": "node network transmit packets dropped sum rate"}
{"graph": "scheduler-e-2-e-scheduling-latency-seconds-quantile", "metricName": "scheduler-e-2-e-scheduling-latency-seconds-quantile", "query": "sum(histogram_quantile(0.99, sum(scheduler_e2e_scheduling_latency_microseconds_bucket) by (le, instance)) / 1e+06)", "legend": "E2E latency", "description": "scheduler e 2 e scheduling latency seconds quantile"}
{"graph": "scheduler-e-2-e-scheduling-latency-seconds-quantile", "metricName": "scheduler-e-2-e-scheduling-latency-seconds-quantile-details", "query": "histogram_quantile(0.99, sum(scheduler_e2e_scheduling_latency_microseconds_bucket) by (le, instance)) / 1e+06", "legend": "E2E latency([[instance]])", "description": "scheduler e 2 e scheduling latency seconds quantile"}
{"graph": "scheduler-total-preemption-attempts", "metricName": "scheduler-total-preemption-attempts", "query": "sum(rate(scheduler_total_preemption_attempts[5m])) by (instance)", "legend": "Preemption attempts", "description": "Scheduler scheduling algorithm latency seconds quantile"}
{"graph": "scheduler-total-preemption-attempts", "metricName": "scheduler-total-preemption-attempts-details", "query": "sum(rate(scheduler_total_preemption_attempts[5m])) by (instance)", "legend": "Preemption attempts([[instance]])", "description": "Scheduler scheduling algorithm latency seconds quantile"}
{"graph": "scheduler-pod-unscheduler", "metricName": "scheduler-pod-unscheduler", "query": "sum(kube_pod_status_scheduled{condition="false"})", "legend": "Scheduling failed pods", "description": "pod unscheduler"}
{"graph": "scheduler-pod-unscheduler", "metricName": "scheduler-pod-unscheduler-details", "query": "sum(kube_pod_status_scheduled{condition="false"})", "legend": "Scheduling failed pods", "description": "pod unscheduler"}
```



### Project Level

Name | Resource Type | Unit | PromQL query
---|---|---|---|
container-cpu-usage | container | mcpu |
container-memory-usage-bytes-sum | container | byte |
container-disk-io | container | bps |
pod-cpu-usage | pod | mcpu |
pod-memory-usage-bytes-sum | pod | byte |
pod-network-io | pod | bps |
pod-network-packet | pod | pps |
pod-disk-io | pod | bps |
workload-cpu-usage | workload | mcpu |
workload-memory-usage-bytes-sum | workload | byte |
workload-network-io | workload | bps |
workload-network-packet | workload | pps |
workload-disk-io | workload | bps |


