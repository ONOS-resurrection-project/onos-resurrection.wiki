# 1.11-Performance and Scale-out

## **Results at a Glance:**

The purpose of this page is to track performance trend and regression through the last 50 Jenkins nightly builds on a subset of the full performance evaluation metrics.  Child pages contain full result details on the latest build. Note that results in this tracking may fluctuate from build to build, due to various experiments and changes made in ONOS.

For test details, check out the [test plans for Scale-Out and Performance](onos-system-test-plans-and-results-test-plans-test-plan-performance-and-scale-out-scpf).

### [Switch Latency](onos-system-test-plans-and-results-test-results-onos-1.11-loon-1.11-performance-and-scale-out-1.11-experiment-ab-topology-switch-link-event-latency) - Last 50 builds SwitchUp and SwitchDown Latency test  (5-node cluster):

![](https://jenkins.onosproject.org/view/QA/job/postjob-BM/lastSuccessfulBuild/artifact/SCPF_Front_Page_Switch_Latency_Test_-_Switch_Up_onos-1.11_50-dates_graph.jpg)![](https://jenkins.onosproject.org/view/QA/job/postjob-BM/lastSuccessfulBuild/artifact/SCPF_Front_Page_Switch_Latency_Test_-_Switch_Down_onos-1.11_50-dates_graph.jpg)

### [Port Latency](onos-system-test-plans-and-results-test-results-onos-1.11-loon-1.11-performance-and-scale-out-1.11-experiment-ab-topology-switch-link-event-latency) - Last 50 builds PortUp and PortDown Latency test  (5-node cluster):

![](https://jenkins.onosproject.org/view/QA/job/postjob-BM/lastSuccessfulBuild/artifact/SCPF_Front_Page_Port_Latency_Test_-_Port_Up_onos-1.11_50-dates_graph.jpg)![](https://jenkins.onosproject.org/view/QA/job/postjob-BM/lastSuccessfulBuild/artifact/SCPF_Front_Page_Port_Latency_Test_-_Port_Down_onos-1.11_50-dates_graph.jpg)

### [Intent Latency](onos-system-test-plans-and-results-test-results-onos-1.11-loon-1.11-performance-and-scale-out-1.11-experiment-c-intent-installremovere-route-latency) - Last 50 builds IntentInstallLat, IntentWithdrawLat and IntentRerouteLat (5-node cluster; 100 intents as batch size):

![](https://jenkins.onosproject.org/view/QA/job/postjob-BM/lastSuccessfulBuild/artifact/SCPF_Front_Page_Intent_Installation_Test_onos-1.11_50-dates_graph.jpg)![](https://jenkins.onosproject.org/view/QA/job/postjob-BM/lastSuccessfulBuild/artifact/SCPF_Front_Page_Intent_Withdrawal_Test_onos-1.11_50-dates_graph.jpg)![](https://jenkins.onosproject.org/view/QA/job/postjob-BM/lastSuccessfulBuild/artifact/SCPF_Front_Page_Intent_Reroute_Test_onos-1.11_50-dates_graph.jpg)

### [Intent Throughput](onos-system-test-plans-and-results-test-results-onos-1.11-loon-1.11-performance-and-scale-out-1.11-experiment-d-intents-operations-throughput) - Last 50 builds "IntentEventTP" test (5-node cluster):

![](https://jenkins.onosproject.org/view/QA/job/postjob-BM/lastSuccessfulBuild/artifact/SCPF_Front_Page_Intent_Throughput_Test_-_neighbors=0_onos-1.11_50-dates_graph.jpg)![](https://jenkins.onosproject.org/view/QA/job/postjob-BM/lastSuccessfulBuild/artifact/SCPF_Front_Page_Intent_Throughput_Test_-_neighbors=4_onos-1.11_50-dates_graph.jpg)

**[Scale Topo Test](onos-system-test-plans-and-results-test-results-onos-1.11-loon-1.11-performance-and-scale-out-1.11-experiment-e-topology-scaling-operation) - Last 50 builds "scaleTopo" test (3-node cluster with scale = 20)**

![](https://jenkins.onosproject.org/view/QA/job/postjob-BM/lastSuccessfulBuild/artifact/SCPF_Front_Page_Scale_Topology_Test_onos-1.11_50-dates_graph.jpg)

### [Flow Throughput](onos-system-test-plans-and-results-test-results-onos-1.11-loon-1.11-performance-and-scale-out-1.11-experiment-f-flow-subsystem-burst-throughput) - Last 50 builds "flowTP1g" tests (5-node cluster)

![](https://jenkins.onosproject.org/view/QA/job/postjob-BM/lastSuccessfulBuild/artifact/SCPF_Front_Page_Flow_Throughput_Test_-_neighbors=0_onos-1.11_50-dates_graph.jpg)

![](https://jenkins.onosproject.org/view/QA/job/postjob-BM/lastSuccessfulBuild/artifact/SCPF_Front_Page_Flow_Throughput_Test_-_neighbors=4_onos-1.11_50-dates_graph.jpg)

### [Cbench](onos-system-test-plans-and-results-test-results-onos-1.11-loon-1.11-performance-and-scale-out-1.11-experiment-g-single-node-onos-cbench) - Last 50 builds "CbenchBM" (single-node, throughput mode):

![](https://jenkins.onosproject.org/view/QA/job/postjob-BM/lastSuccessfulBuild/artifact/SCPF_Front_Page_Cbench_Test_onos-1.11_50-dates_graph.jpg)

### [Single Bench Flow Latency Test](onos-system-test-plans-and-results-test-results-onos-1.11-loon-1.11-performance-and-scale-out-1.11-experiment-i-single-bench-flow-latency-test) - Last 50 builds SingleBenchFlow Latency test:

![](https://jenkins.onosproject.org/view/QA/job/postjob-BM/lastSuccessfulBuild/artifact/SCPF_Front_Page_Batch_Flow_Test_-_Post_onos-1.11_50-dates_graph.jpg)![](https://jenkins.onosproject.org/view/QA/job/postjob-BM/lastSuccessfulBuild/artifact/SCPF_Front_Page_Batch_Flow_Test_-_Del_onos-1.11_50-dates_graph.jpg)

### [Host Add Latency](onos-system-test-plans-and-results-test-results-onos-1.11-loon-1.11-performance-and-scale-out-1.11-experiment-l-host-add-latency) - Last 50 builds HostAdd Latency test  (5-node cluster):

![](https://jenkins.onosproject.org/view/QA/job/postjob-BM/lastSuccessfulBuild/artifact/SCPF_Front_Page_Host_Latency_Test_onos-1.11_50-dates_graph.jpg)

### [Mastership Failover Latency](onos-system-test-plans-and-results-test-results-onos-1.11-loon-1.11-performance-and-scale-out-1.11-experiment-m-mastership-failover-latency) - Last 50 builds:

![](https://jenkins.onosproject.org/view/QA/job/postjob-BM/lastSuccessfulBuild/artifact/SCPF_Front_Page_Mastership_Failover_Test_onos-1.11_50-dates_graph.jpg)
