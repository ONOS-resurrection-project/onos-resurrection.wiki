# 1.8.4: Experiment D - Intents Operations Throughput

System Env:

* Server: Dual XeonE5-2670 v2 2.5GHz; 64GB DDR3; 512GB SSD
* 1Gbps NIC
* JAVA\_OPTS="${JAVA\_OPTS:--Xms8G -Xmx8G}"

ONOS Apps:

* drivers, null, intentperf

ONOS Config:

* cfg set org.onosproject.store.flow.impl.DistributedFlowRuleStore backupEnabled true
* cfg set org.onosproject.net.intent.impl.IntentManager skipReleaseResourcesOnWithdrawal true
* cfg set org.onosproject.net.intent.impl.compiler.IntentConfigurableRegistrator useFlowObjectives true (when using flow objective intents compiler)

![](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/unknown-macro-5.png)

![Bar chart for Intent Event Throughput events/second with Neighbors = 0](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/chart4177700328118773280.png)![Bar chart for Intent Event Throughput events/second with Neighbors = all](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/chart5404367220484052618.png)

![](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/unknown-macro-5.png)

![Bar chart for Intent Event Throughput With FlowObj events/second with Neighbors = 0](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/chart15353528900268947815.png)![Bar chart for Intent Event Throughput With FlowObj events/second with Neighbors = all](https://raw.githubusercontent.com/wiki/bhuiyan-chafi/onos-classic/assets/chart2435384772386057852.png)
