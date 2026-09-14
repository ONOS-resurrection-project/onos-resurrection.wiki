# 1.10: Experiment D - Intents Operations Throughput

System Env:

* Server: Dual XeonE5-2670 v2 2.5GHz; 64GB DDR3; 512GB SSD
* 1Gbps NIC
* JAVA\_OPTS="${JAVA\_OPTS:--Xms8G -Xmx8G}"

ONOS Apps:

* drivers, null, intentperf

ONOS Config:

* cfg set org.onosproject.net.intent.impl.IntentManager skipReleaseResourcesOnWithdrawal true
* cfg set org.onosproject.net.intent.impl.compiler.IntentConfigurableRegistrator useFlowObjectives true (when using flow objective intents compiler)
* cfg set [org.onosproject.net](http://org.onosproject.net).intent.impl.compiler.IntentConfigurableRegistrator defaultFlowObjectiveCompiler [org.onosproject.net](http://org.onosproject.net).intent.impl.compiler.LinkCollectionIntentObjectiveCompiler (when using flow objective intents compiler)

![](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/unknown-macro-5.png)

![](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/scpfintenteventtp_onos-1.10_no-neighbors_oldflow_graph.jpg)![](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/scpfintenteventtp_onos-1.10_all-neighbors_oldflow_graph.jpg)

![](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/unknown-macro-5.png)

![](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/scpfintenteventtpwithflowobj_onos-1.10_no-neighbors_flowobj_oldflow_graph.jpg)![](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/scpfintenteventtpwithflowobj_onos-1.10_all-neighbors_flowobj_oldflow_graph.jpg)
