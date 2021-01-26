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

Graph | Metric Name | PromQL Query | Legend | Description
---|---|---|---|---|
apiserver-request-latency | apiserver-request-latency-milliseconds-avg | avg(apiserver_request_latencies_sum / apiserver_request_latencies_count) by (instance) /1e+06 | [[instance]] | apiserver request latency milliseconds avg
apiserver-request-latency | apiserver-request-latency-milliseconds-avg-details | avg(apiserver_request_latencies_sum / apiserver_request_latencies_count) by (instance, verb) /1e+06 | [[verb]]([[instance]]) | apiserver request latency milliseconds avg
apiserver-request-count | apiserver-request-count-sum-rate | sum(rate(apiserver_request_count[5m])) by (instance) | [[instance]] | apiserver request count sum rate
apiserver-request-count | apiserver-request-count-sum-rate-details | sum(rate(apiserver_request_count[5m])) by (instance, code) | [[code]]([[instance]]) | apiserver request count sum rate
cluster-cpu-usage | cluster-cpu-usage-seconds-sum-rate | 1 - (avg(irate(node_cpu_seconds_total{mode="idle"}[5m]))) | CPU usage | cluster cpu usage seconds sum rate
cluster-cpu-usage | cluster-cpu-usage-seconds-sum-rate-details | 1 - (avg(irate(node_cpu_seconds_total{mode="idle"}[5m])) by (instance)) | [[instance]] | cluster cpu usage seconds sum rate
cluster-cpu-load | cluster-cpu-load-5 | sum(node_load5) by (instance) | Load5([[instance]]) | cluster cpu load 5
cluster-cpu-load | cluster-cpu-load-1 | sum(node_load1) by (instance) | Load1([[instance]]) | cluster cpu load 1
cluster-cpu-load | cluster-cpu-load-15 | sum(node_load15) by (instance) | Load15([[instance]]) | cluster cpu load 15
cluster-cpu-load | cluster-cpu-load-5-details | sum(node_load5) by (instance) | Load5([[instance]]) | cluster cpu load 5
cluster-cpu-load | cluster-cpu-load-1-details | sum(node_load1) by (instance) | Load1([[instance]]) | cluster cpu load 1
cluster-cpu-load | cluster-cpu-load-15-details | sum(node_load15) by (instance) | Load15([[instance]]) | cluster cpu load 15
cluster-memory-usage | cluster-memory-usage-percent | 1 - sum(node_memory_MemAvailable_bytes) / sum(node_memory_MemTotal_bytes) | Memory usage | cluster memory usage percent
cluster-memory-usage | cluster-memory-usage-percent-details | 1 - sum(node_memory_MemAvailable_bytes) by (instance) / sum(node_memory_MemTotal_bytes) by (instance) | [[instance]] | cluster memory usage percent
cluster-fs-usage-percent | cluster-fs-usage-percent | (sum(node_filesystem_size_bytes{device!~"rootfs|HarddiskVolume.+"}) - sum(node_filesystem_free_bytes{device!~"rootfs|HarddiskVolume.+"}) ) / sum(node_filesystem_size_bytes{device!~"rootfs|HarddiskVolume.+"}) | Disk usage | cluster fs usage percent
cluster-fs-usage-percent | cluster-fs-usage-percent-details | (sum(node_filesystem_size_bytes{device!~"rootfs|HarddiskVolume.+"}) by (instance) - sum(node_filesystem_free_bytes{device!~"rootfs|HarddiskVolume.+"}) by (instance)) / sum(node_filesystem_size_bytes{device!~"rootfs|HarddiskVolume.+"}) by (instance) | [[instance]] | cluster fs usage percent
cluster-disk-io | cluster-disk-io-reads-bytes-sum-rate | sum(rate(node_disk_read_bytes_total[5m])) | Read | cluster disk io reads bytes sum rate
cluster-disk-io | cluster-disk-io-writes-bytes-sum-rate | sum(rate(node_disk_written_bytes_total[5m])) | Write | cluster disk io writes bytes sum rate
cluster-disk-io | cluster-disk-io-reads-bytes-sum-rate-details | sum(rate(node_disk_read_bytes_total[5m])) by (instance) | Read([[instance]]) | cluster disk io reads bytes sum rate
cluster-disk-io | cluster-disk-io-writes-bytes-sum-rate-details | sum(rate(node_disk_written_bytes_total[5m])) by (instance) | Write([[instance]]) | cluster disk io writes bytes sum rate
cluster-network-io | cluster-network-transmit-bytes-sum | sum(rate(node_network_transmit_bytes_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) | Transmit | cluster network transmit bytes sum rate
cluster-network-io | cluster-network-receive-bytes-sum | sum(rate(node_network_receive_bytes_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) | Receive | cluster network receive bytes sum rate
cluster-network-io | cluster-network-transmit-bytes-sum-details | sum(rate(node_network_transmit_bytes_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) by (instance) | Transmit([[instance]]) | cluster network transmit bytes sum rate
cluster-network-io | cluster-network-receive-bytes-sum-details | sum(rate(node_network_receive_bytes_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) by (instance) | Receive([[instance]]) | cluster network receive bytes sum rate
cluster-network-packet | cluster-network-receive-errors-sum | sum(rate(node_network_receive_errs_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) | Receive errors | cluster network receive errors sum
cluster-network-packet | cluster-network-receive-packets-sum | sum(rate(node_network_receive_packets_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) | Receive packets | cluster network receive packets sum
cluster-network-packet | cluster-network-transmit-errors-sum | sum(rate(node_network_transmit_errs_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) | Transmit errors | cluster network transmit errors sum
cluster-network-packet | cluster-network-receive-packets-dropped-sum | sum(rate(node_network_receive_drop_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) | Receive dropped | cluster network receive packets dropped sum
cluster-network-packet | cluster-network-transmit-packets-dropped-sum | sum(rate(node_network_transmit_drop_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) | Transmit dropped | cluster network transmit packets dropped sum
cluster-network-packet | cluster-network-transmit-packets-sum | sum(rate(node_network_transmit_packets_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) | Transmit packets | cluster network transmit packets sum
cluster-network-packet | cluster-network-receive-errors-sum-details | sum(rate(node_network_receive_errs_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) by (instance) | Receive errors([[instance]]) | cluster network receive errors sum
cluster-network-packet | cluster-network-receive-packets-sum-details | sum(rate(node_network_receive_packets_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) by (instance) | Receive packets([[instance]]) | cluster network receive packets sum
cluster-network-packet | cluster-network-transmit-errors-sum-details | sum(rate(node_network_transmit_errs_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) by (instance) | Transmit errors([[instance]]) | cluster network transmit errors sum
cluster-network-packet | cluster-network-receive-packets-dropped-sum-details | sum(rate(node_network_receive_drop_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) by (instance) | Receive dropped([[instance]]) | cluster network receive packets dropped sum
cluster-network-packet | cluster-network-transmit-packets-dropped-sum-details | sum(rate(node_network_transmit_drop_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) by (instance) | Transmit dropped([[instance]]) | cluster network transmit packets dropped sum
cluster-network-packet | cluster-network-transmit-packets-sum-details | sum(rate(node_network_transmit_packets_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*"}[5m])) by (instance) | Transmit packets([[instance]]) | cluster network transmit packets sum
controllermanager-queue-depth | controllermanager-volumes-depth | sum(volumes_depth) | Volumes depth | controllermanager volumes depth
controllermanager-queue-depth | controllermanager-deployment-depth | sum(deployment_depth) | Deployment depth | controllermanager deployment adds
controllermanager-queue-depth | controllermanager-replicaset-depth | sum(replicaset_depth) | Replicaset depth | controllermanager replicaset depth
controllermanager-queue-depth | controllermanager-service-depth | sum(service_depth) | Service depth | controllermanager service depth
controllermanager-queue-depth | controllermanager-serviceaccount-depth | sum(serviceaccount_depth) | Serviceaccount depth | controllermanager serviceaccount depth
controllermanager-queue-depth | controllermanager-endpoint-depth | sum(endpoint_depth) | Endpoint depth | controllermanager endpoint depth
controllermanager-queue-depth | controllermanager-daemonset-depth | sum(daemonset_depth) | Daemonset depth | controllermanager daemonset depth
controllermanager-queue-depth | controllermanager-deployment-depth | sum(deployment_depth) | Deployment depth | controllermanager deployment depth
controllermanager-queue-depth | controllermanager-statefulset-depth | sum(statefulset_depth) | Statefulset depth | controllermanager statefulset adds
controllermanager-queue-depth | controllermanager-replicationmanager-depth | sum(replicationmanager_depth) | ReplicationManager depth | controllermanager replicationmanager adds
controllermanager-queue-depth | controllermanager-deployment-depth-details | sum(deployment_depth) by (instance) | Deployment depth([[instance]]) | controllermanager deployment adds
controllermanager-queue-depth | controllermanager-volumes-depth-details | sum(volumes_depth) by (instance) | Volumes depth([[instance]]) | controllermanager volumes depth
controllermanager-queue-depth | controllermanager-replicaset-depth-details | sum(replicaset_depth) by (instance) | Replicaset depth([[instance]]) | controllermanager replicaset depth
controllermanager-queue-depth | controllermanager-service-depth-details | sum(service_depth) by (instance) | Service depth([[instance]]) | controllermanager service depth
controllermanager-queue-depth | controllermanager-serviceaccount-depth-details | sum(serviceaccount_depth) by (instance) | Serviceaccount depth([[instance]]) | controllermanager serviceaccount depth
controllermanager-queue-depth | controllermanager-endpoint-depth-details | sum(endpoint_depth) by (instance) | Endpoint depth([[instance]]) | controllermanager endpoint depth
controllermanager-queue-depth | controllermanager-daemonset-depth-details | sum(daemonset_depth) by (instance) | Daemonset depth([[instance]]) | controllermanager daemonset depth
controllermanager-queue-depth | controllermanager-deployment-depth-details | sum(deployment_depth) by (instance) | Deployment depth([[instance]]) | controllermanager deployment depth
controllermanager-queue-depth | controllermanager-statefulset-depth-details | sum(statefulset_depth) by (instance) | Statefulset depth([[instance]]) | controllermanager statefulset adds
controllermanager-queue-depth | controllermanager-replicationmanager-depth-details | sum(replicationmanager_depth) by (instance) | ReplicationManager depth([[instance]]) | controllermanager replicationmanager adds
etcd-server-leader-sum | etcd-server-leader-sum | max(etcd_server_has_leader) | Has leader | etcd server leader sum
etcd-server-leader-sum | etcd-server-leader-sum-details | max(etcd_server_has_leader) | Has leader | etcd server leader sum
etcd-server-failed-proposal | etcd-server-failed-proposal | sum(etcd_server_proposals_failed_total) | Failed proposal | etcd Server failed proposal
etcd-server-failed-proposal | etcd-server-failed-proposal-details | sum(etcd_server_proposals_failed_total) | Failed proposal | etcd Server failed proposal
etcd-leader-change | etcd-server-leader-changes-seen-sum-increase | max(etcd_server_leader_changes_seen_total) | Number of leader changes per hour | etcd server leader changes seen sum increase
etcd-leader-change | etcd-server-leader-changes-seen-sum-increase-details | max(etcd_server_leader_changes_seen_total) | Number of leader changes per hour | etcd server leader changes seen sum increase
etcd-grpc-client | etcd-grpc-client-receive-bytes-sum-rate | sum(rate(etcd_network_client_grpc_received_bytes_total[5m])) | Client traffic in | etcd grpc client receive bytes sum rate
etcd-grpc-client | etcd-grpc-client-transmit-bytes-sum-rate | sum(rate(etcd_network_client_grpc_sent_bytes_total[5m])) | Client traffic out | etcd grpc client transmit bytes sum rate
etcd-grpc-client | etcd-grpc-client-receive-bytes-sum-rate-details | sum(rate(etcd_network_client_grpc_received_bytes_total[5m])) by (instance) | Client traffic in([[instance]]) | etcd grpc client receive bytes sum rate
etcd-grpc-client | etcd-grpc-client-transmit-bytes-sum-rate-details | sum(rate(etcd_network_client_grpc_sent_bytes_total[5m])) by (instance) | Client traffic out([[instance]]) | etcd grpc client transmit bytes sum rate
etcd-db-bytes-sum | etcd-db-bytes-sum | sum(etcd_debugging_mvcc_db_total_size_in_bytes) | DB size | etcd db bytes sum
etcd-db-bytes-sum | etcd-db-bytes-sum-details | sum(etcd_debugging_mvcc_db_total_size_in_bytes) by (instance) | DB size([[instance]]) | etcd db bytes sum
etcd-stream | etcd-active-watch-stream | sum(grpc_server_started_total{grpc_service="etcdserverpb.Watch",grpc_type="bidi_stream"}) - sum(grpc_server_handled_total{grpc_service="etcdserverpb.Watch",grpc_type="bidi_stream"}) | Watch streams | Etcd watch stream
etcd-stream | etcd-lease-watch-stream | sum(grpc_server_started_total{grpc_service="etcdserverpb.Lease",grpc_type="bidi_stream"}) - sum(grpc_server_handled_total{grpc_service="etcdserverpb.Lease",grpc_type="bidi_stream"}) | Lease watch stream | Etcd lease stream
etcd-stream | etcd-active-watch-stream-details | sum(grpc_server_started_total{grpc_service="etcdserverpb.Watch",grpc_type="bidi_stream"}) by (instance) - sum(grpc_server_handled_total{grpc_service="etcdserverpb.Watch",grpc_type="bidi_stream"}) by (instance) | Watch streams([[instance]]) | Etcd watch stream
etcd-stream | etcd-lease-watch-stream-details | sum(grpc_server_started_total{grpc_service="etcdserverpb.Lease",grpc_type="bidi_stream"}) by (instance) - sum(grpc_server_handled_total{grpc_service="etcdserverpb.Lease",grpc_type="bidi_stream"}) by (instance) | Lease watch stream([[instance]]) | Etcd lease stream
etcd-peer-traffic | etcd-peer-traffic-in | sum(rate(etcd_network_peer_received_bytes_total[5m])) | Traffic in" | Etcd peer traffic in
etcd-peer-traffic | etcd-peer-traffic-out | sum(rate(etcd_network_peer_sent_bytes_total[5m])) | Traffic out" | Etcd peer traffic out
etcd-peer-traffic | etcd-peer-traffic-in-details | sum(rate(etcd_network_peer_received_bytes_total[5m])) by (instance) | Traffic in([[instance]]) | Etcd peer traffic in
etcd-peer-traffic | etcd-peer-traffic-out-details | sum(rate(etcd_network_peer_sent_bytes_total[5m])) by (instance) | Traffic out([[instance]]) | Etcd peer traffic out
etcd-raft-proposals | etcd-server-proposals-committed-sum-increase | sum(rate(etcd_server_proposals_committed_total[5m])) | Proposal commit rate | etcd server proposals committed sum increase
etcd-raft-proposals | etcd-server-proposals-applied-sum-increase | sum(rate(etcd_server_proposals_applied_total[5m])) | Proposal applied | etcd server proposals applied sum increase
etcd-raft-proposals | etcd-server-proposals-failed-sum-increase | sum(rate(etcd_server_proposals_failed_total[5m])) | Proposal failed | etcd server proposals failed sum increase
etcd-raft-proposals | etcd-server-proposals-pending-sum-increase | sum(etcd_server_proposals_pending) | Proposal pending | etcd server proposals pending sum increase
etcd-raft-proposals | etcd-server-proposals-committed-sum-increase-details | sum(rate(etcd_server_proposals_committed_total[5m])) by (instance) | Proposal commit rate([[instance]]) | etcd server proposals committed sum increase
etcd-raft-proposals | etcd-server-proposals-applied-sum-increase-details | sum(rate(etcd_server_proposals_applied_total[5m])) by (instance) | Proposal applied([[instance]]) | etcd server proposals applied sum increase
etcd-raft-proposals | etcd-server-proposals-failed-sum-increase-details | sum(rate(etcd_server_proposals_failed_total[5m])) by (instance) | Proposal failed([[instance]]) | etcd server proposals failed sum increase
etcd-raft-proposals | etcd-server-proposals-pending-sum-increase-details | sum(etcd_server_proposals_pending) by (instance) | Proposal pending([[instance]]) | etcd server proposals pending sum increase
etcd-rpc-rate | etcd-rpc-rate | sum(rate(grpc_server_started_total{grpc_type="unary"}[5m])) | RPC rate | rpc-rate
etcd-rpc-rate | etcd-rpc-rate-failed | sum(rate(grpc_server_handled_total{grpc_type="unary",grpc_code!="OK"}[5m])) | Rpc failed rate | rpc-rate
etcd-rpc-rate | etcd-rpc-rate-details | sum(rate(grpc_server_started_total{grpc_type="unary"}[5m])) by (instance) | Rpc rate([[instance]]) | rpc-rate
etcd-rpc-rate | etcd-rpc-rate-failed-details | sum(rate(grpc_server_handled_total{grpc_type="unary",grpc_code!="OK"}[5m])) by (instance) | Rpc failed rate([[instance]]) | rpc-rate
etcd-disk-operate | etcd-latency-distributions-of-commit-called-by-backend | sum(rate(etcd_disk_backend_commit_duration_seconds_sum[1m])) | Commit latency called by backend | The latency distributions of commit called by backend
etcd-disk-operate | etcd-latency-distributions-of-fsync-called-by-wal | sum(rate(etcd_disk_wal_fsync_duration_seconds_sum[1m])) | Fsync latency called by wal | The latency distributions of fsync called by wal
etcd-disk-operate | etcd-latency-distributions-of-commit-called-by-backend-details | sum(rate(etcd_disk_backend_commit_duration_seconds_sum[1m])) by (instance) | Commit latency called by backend([[instance]]) | The latency distributions of commit called by backend
etcd-disk-operate | etcd-latency-distributions-of-fsync-called-by-wal-details | sum(rate(etcd_disk_wal_fsync_duration_seconds_sum[1m])) by (instance) | Fsync latency called by wal([[instance]]) | The latency distributions of fsync called by wal
etcd-sync-duration | etcd-disk-wal-fsync-duration-seconds-sum-quantile | sum(histogram_quantile(0.99, sum(rate(etcd_disk_wal_fsync_duration_seconds_bucket[5m])) by (instance, le))) | WAL fsync | etcd disk wal fsync duration seconds sum quantile
etcd-sync-duration | etcd-disk-commit-duration-seconds-sum-quantile | sum(histogram_quantile(0.99, sum(rate(etcd_disk_backend_commit_duration_seconds_bucket[5m])) by (instance, le))) | DB fsync | etcd disk commit duration seconds sum quantile
etcd-sync-duration | etcd-disk-wal-fsync-duration-seconds-sum-quantile-details | histogram_quantile(0.99, sum(rate(etcd_disk_wal_fsync_duration_seconds_bucket[5m])) by (instance, le)) | WAL fsync([[instance]]) | etcd disk wal fsync duration seconds sum quantile
etcd-sync-duration | etcd-disk-commit-duration-seconds-sum-quantile-details | histogram_quantile(0.99, sum(rate(etcd_disk_backend_commit_duration_seconds_bucket[5m])) by (instance, le)) | DB fsync([[instance]]) | etcd disk commit duration seconds sum quantile
fluentd-input-record-number | input-record-number | sum(rate(fluentd_input_status_num_records_total[5m])) | Input record number | Fluentd input status num records total
fluentd-input-record-number | input-record-number-details | sum(rate(fluentd_input_status_num_records_total[5m])) by (instance) | Input record number([[instance]]) | Fluentd input status num records total
fluentd-output-record-number | output-record-number | sum(rate(fluentd_output_status_num_records_total[5m])) | Output record number | Fluentd output status num records total
fluentd-output-record-number | output-record-number-details | sum(rate(fluentd_output_status_num_records_total[5m])) by (instance) | Output record number([[instance]]) | Fluentd output status num records total
fluentd-output-errors | output-errors | sum(rate(fluentd_output_status_num_errors[5m])) | Plugin Output errors | Fluentd output errors number
fluentd-output-errors | output-errors-details | sum(rate(fluentd_output_status_num_errors[5m])) by (type) | Plugin([[type]]) | Fluentd output errors number
fluentd-buffer-queue-length | buffer-queue-length | sum(rate(fluentd_output_status_buffer_queue_length[5m])) | Buffer queue | Fluentd Buffer queue length
fluentd-buffer-queue-length | buffer-queue-length-details | sum(rate(fluentd_output_status_buffer_queue_length[5m])) by (instance) | [[instance]] | Fluentd Buffer queue length
ingresscontroller-nginx-connection | ingresscontroller-nginx-connection-reading | sum(nginx_ingress_controller_nginx_process_connections{state="reading"}) | Reading | ingresscontroller nginx connection reading
ingresscontroller-nginx-connection | ingresscontroller-nginx-connection-waiting | sum(nginx_ingress_controller_nginx_process_connections{state="waiting"}) | Waiting | ingresscontroller nginx connection waiting
ingresscontroller-nginx-connection | ingresscontroller-nginx-connection-writing | sum(nginx_ingress_controller_nginx_process_connections{state="writing"}) | Writing | ingresscontroller nginx connection writing
ingresscontroller-nginx-connection | ingresscontroller-nginx-connection-accepted | sum(ceil(increase(nginx_ingress_controller_nginx_process_connections_total{state="accepted"}[5m]))) | Accepted | ingresscontroller nginx connection accepted
ingresscontroller-nginx-connection | ingresscontroller-nginx-connection-active | sum(ceil(increase(nginx_ingress_controller_nginx_process_connections_total{state="active"}[5m]))) | Active | ingresscontroller nginx connection active
ingresscontroller-nginx-connection | ingresscontroller-nginx-connection-handled | sum(ceil(increase(nginx_ingress_controller_nginx_process_connections_total{state="handled"}[5m]))) | Handled | ingresscontroller nginx connection handled
ingresscontroller-nginx-connection | ingresscontroller-nginx-connection-reading-details | sum(nginx_ingress_controller_nginx_process_connections{state="reading"}) by (instance) | Reading([[instance]]) | ingresscontroller nginx connection reading
ingresscontroller-nginx-connection | ingresscontroller-nginx-connection-waiting-details | sum(nginx_ingress_controller_nginx_process_connections{state="waiting"}) by (instance) | Waiting([[instance]]) | ingresscontroller nginx connection waiting
ingresscontroller-nginx-connection | ingresscontroller-nginx-connection-writing-details | sum(nginx_ingress_controller_nginx_process_connections{state="writing"}) by (instance) | Writing([[instance]]) | ingresscontroller nginx connection writing
ingresscontroller-nginx-connection | ingresscontroller-nginx-connection-accepted-details | sum(ceil(increase(nginx_ingress_controller_nginx_process_connections_total{state="accepted"}[5m]))) by (instance) | Accepted([[instance]]) | ingresscontroller nginx connection accepted
ingresscontroller-nginx-connection | ingresscontroller-nginx-connection-active-details | sum(ceil(increase(nginx_ingress_controller_nginx_process_connections_total{state="active"}[5m]))) by (instance) | Active([[instance]]) | ingresscontroller nginx connection active
ingresscontroller-nginx-connection | ingresscontroller-nginx-connection-handled-details | sum(ceil(increase(nginx_ingress_controller_nginx_process_connections_total{state="handled"}[5m]))) by (instance) | Handled([[instance]]) | ingresscontroller nginx connection handled
ingresscontroller-request-process-time | ingresscontroller-nginx-process-seconds-by-host | topk(10, histogram_quantile(0.95,sum by (le, host)(rate(nginx_ingress_controller_request_duration_seconds_bucket{host!="_"}[5m])))) | Request duration(host:[[host]]) | top 10 ingresscontroller nginx request duration by host
ingresscontroller-request-process-time | ingresscontroller-nginx-process-seconds-by-host-details | topk(10, histogram_quantile(0.95,sum by (le, host, path)(rate(nginx_ingress_controller_request_duration_seconds_bucket{host!="_"}[5m])))) | Request duration(host:[[host]] path:[[path]]) | top 10 ingresscontroller nginx request duration by path
node-cpu-usage | node-cpu-usage-seconds-sum-rate | 1 - (avg(irate(node_cpu_seconds_total{mode="idle", instance=~"$instance"}[5m])) by (instance)) | CPU | node cpu usage seconds sum rate
node-cpu-usage | node-cpu-usage-seconds-sum-rate-details | avg(irate(node_cpu_seconds_total{mode!="idle", instance=~"$instance"}[5m]))by (mode) | [[mode]] | node cpu usage seconds sum rate
node-cpu-load | node-cpu-load-1 | sum(node_load1{instance=~"$instance"}) | Load1 | node cpu load 1
node-cpu-load | node-cpu-load-15 | sum(node_load15{instance=~"$instance"}) | Load15 | node cpu load 15
node-cpu-load | node-cpu-load-5 | sum(node_load5{instance=~"$instance"}) | Load5 | node cpu load 5
node-cpu-load | node-cpu-load-1-details | sum(node_load1{instance=~"$instance"}) | Load1 | node cpu load 1
node-cpu-load | node-cpu-load-15-details | sum(node_load15{instance=~"$instance"}) | Load15 | node cpu load 15
node-cpu-load | node-cpu-load-5-details | sum(node_load5{instance=~"$instance"}) | Load5 | node cpu load 5
node-memory-usage | node-memory-usage-percent | 1 - sum(node_memory_MemAvailable_bytes{instance=~"$instance"}) / sum(node_memory_MemTotal_bytes{instance=~"$instance"}) | Memory usage | node memory usage percent
node-memory-usage | node-memory-usage-percent-details | 1 - sum(node_memory_MemAvailable_bytes{instance=~"$instance"}) / sum(node_memory_MemTotal_bytes{instance=~"$instance"}) | Memory usage | node memory usage percent
node-fs-usage-percent | node-fs-usage-percent | (sum(node_filesystem_size_bytes{device!~"rootfs|HarddiskVolume.+",instance=~"$instance"}) - sum(node_filesystem_free_bytes{device!~"rootfs|HarddiskVolume.+",instance=~"$instance"}) ) / sum(node_filesystem_size_bytes{device!~"rootfs|HarddiskVolume.+",instance=~"$instance"}) | Disk usage | node fs usage percent
node-fs-usage-percent | node-fs-usage-percent-details | (sum(node_filesystem_size_bytes{device!~"rootfs|HarddiskVolume.+",instance=~"$instance"}) by (device) - sum(node_filesystem_free_bytes{device!~"rootfs|HarddiskVolume.+",instance=~"$instance"}) by (device)) / sum(node_filesystem_size_bytes{device!~"rootfs|HarddiskVolume.+",instance=~"$instance"}) by (device) | [[device]] | node fs usage percent
node-disk-io | node-disk-io-writes-bytes-sum-rate | sum(rate(node_disk_written_bytes_total{instance=~"$instance", device!~"HarddiskVolume.+"}[5m])) | Write | node disk io writes bytes sum rate
node-disk-io | node-disk-io-reads-bytes-sum-rate | sum(rate(node_disk_read_bytes_total{instance=~"$instance", device!~"HarddiskVolume.+"}[5m])) | Read | node disk io reads bytes sum rate
node-disk-io | node-disk-io-writes-bytes-sum-rate-details | sum(rate(node_disk_written_bytes_total{instance=~"$instance", device!~"HarddiskVolume.+"}[5m])) by (device) | Write([[device]]) | node disk io writes bytes sum rate
node-disk-io | node-disk-io-reads-bytes-sum-rate-details | sum(rate(node_disk_read_bytes_total{instance=~"$instance", device!~"HarddiskVolume.+"}[5m])) by (device) | Read([[device]]) | node disk io reads bytes sum rate
node-network-io | node-network-transmit-bytes-sum-rate | sum(rate(node_network_transmit_bytes_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) | Transmit | node network transmit bytes sum rate
node-network-io | node-network-receive-bytes-sum-rate | sum(rate(node_network_receive_bytes_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) | Receive | node network receive bytes sum rate
node-network-io | node-network-transmit-bytes-sum-rate-details | sum(rate(node_network_transmit_bytes_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) by (device) | Transmit([[device]]) | node network transmit bytes sum rate
node-network-io | node-network-receive-bytes-sum-rate-details | sum(rate(node_network_receive_bytes_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) by (device) | Receive([[device]]) | node network receive bytes sum rate
node-network-packet | node-network-receive-packets-dropped-sum-rate | sum(rate(node_network_receive_drop_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) | Receive packets | node network receive packets dropped sum rate
node-network-packet | node-network-transmit-packets-sum-rate | sum(rate(node_network_transmit_packets_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) | Transmit packets | node network transmit packets sum rate
node-network-packet | node-network-receive-packets-sum-rate | sum(rate(node_network_receive_packets_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) | Receive packets | node network receive packets sum rate
node-network-packet | node-network-transmit-errors-sum-rate | sum(rate(node_network_transmit_errs_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) | Transmit errors | node network transmit errors sum rate
node-network-packet | node-network-receive-errors-sum-rate | sum(rate(node_network_receive_errs_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) | Receive packets | node network receive errors sum rate
node-network-packet | node-network-transmit-packets-dropped-sum-rate | sum(rate(node_network_transmit_drop_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) | Transmit dropped | node network transmit packets dropped sum rate
node-network-packet | node-network-receive-packets-dropped-sum-rate-details | sum(rate(node_network_receive_drop_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) by (device) | Receive packets([[device]]) | node network receive packets dropped sum rate
node-network-packet | node-network-transmit-packets-sum-rate-details | sum(rate(node_network_transmit_packets_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) by (device) | Transmit packets([[device]]) | node network transmit packets sum rate
node-network-packet | node-network-receive-packets-sum-rate-details | sum(rate(node_network_receive_packets_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) by (device) | Receive packets([[device]]) | node network receive packets sum rate
node-network-packet | node-network-transmit-errors-sum-rate-details | sum(rate(node_network_transmit_errs_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) by (device) | Transmit errors([[device]]) | node network transmit errors sum rate
node-network-packet | node-network-receive-errors-sum-rate-details | sum(rate(node_network_receive_errs_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) by (device) | Receive packets([[device]]) | node network receive errors sum rate
node-network-packet | node-network-transmit-packets-dropped-sum-rate-details | sum(rate(node_network_transmit_drop_total{device!~"lo|veth.*|docker.*|flannel.*|cali.*|cbr.*",instance=~"$instance"}[5m])) by (device) | Transmit dropped([[device]]) | node network transmit packets dropped sum rate
scheduler-e-2-e-scheduling-latency-seconds-quantile | scheduler-e-2-e-scheduling-latency-seconds-quantile | sum(histogram_quantile(0.99, sum(scheduler_e2e_scheduling_latency_microseconds_bucket) by (le, instance)) / 1e+06) | E2E latency | scheduler e 2 e scheduling latency seconds quantile
scheduler-e-2-e-scheduling-latency-seconds-quantile | scheduler-e-2-e-scheduling-latency-seconds-quantile-details | histogram_quantile(0.99, sum(scheduler_e2e_scheduling_latency_microseconds_bucket) by (le, instance)) / 1e+06 | E2E latency([[instance]]) | scheduler e 2 e scheduling latency seconds quantile
scheduler-total-preemption-attempts | scheduler-total-preemption-attempts | sum(rate(scheduler_total_preemption_attempts[5m])) by (instance) | Preemption attempts | Scheduler scheduling algorithm latency seconds quantile
scheduler-total-preemption-attempts | scheduler-total-preemption-attempts-details | sum(rate(scheduler_total_preemption_attempts[5m])) by (instance) | Preemption attempts([[instance]]) | Scheduler scheduling algorithm latency seconds quantile
scheduler-pod-unscheduler | scheduler-pod-unscheduler | sum(kube_pod_status_scheduled{condition="false"}) | Scheduling failed pods | pod unscheduler
scheduler-pod-unscheduler | scheduler-pod-unscheduler-details | sum(kube_pod_status_scheduled{condition="false"}) | Scheduling failed pods | pod unscheduler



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


