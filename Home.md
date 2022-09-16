Welcome to the HWMgmt-DeviceMgr-PSME wiki!

The DeviceMgr-PSME is derived from the Intel RackScale PSME. The following changes from the RackScale-PSME have been noted:
* The RackScale PSME consisted of a generic Redfish application and multiple “agents”, which were deployed in specific environments. The network agent was run on a switch. In the DeviceMgr-PSME has disabled all agents except for the network agent and the chassis agent, both of which were heavily modified for the current needs.
* The RackScale-PSME's network agent did not expose a System resource
* The RackScale-PSME used libmicrohttpd for HTTP, not libnghttp2 
