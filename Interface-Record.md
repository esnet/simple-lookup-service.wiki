# This page describes the InterfaceRecord API

# InterfaceRecord

### ***package*** - net.es.lookup.records.network

### *extends* [Record](https://code.google.com/p/simple-lookup-service/wiki/Record)

The Interface Record is used to describe a network Interface. It extends the parent "Record". The constructor and methods exposed are described below:

**Constructor**
|| InterfaceRecord() || Call the parent's constructor with the type set to "interface" ||

**Methods**
|| String getInterfaceName() || Return Interface name ||
|| void setInterfaceName(String InterfaceName) || Set the Interface name. Throw error if it cannot be set (If string is empty or null, etc) ||
|| List getDomains() || Returns the list of DNS domains || 
|| void setDomains(List domains) || Set the list of DNS domains. Check if it is valid DNS ||
|| List getAddresses() || Return a list of InetAddresses ||
|| void setAddresses(List addresses) || set the list of InetAddresses ||
|| String getSubnet() || Return subnet address as a String ||
|| void setSubnet(String subnet) || Set subnet. Check format(xxx.xxx.xxx.xxx/yyy) before setting and throw error format is not right ||
|| void setSubnet(InetAddress address, int mask) || Convert to string and then set subnet ||
|| int getCapacity() || Return capacity of interface ||
|| void setCapacity(int capacity) || Set the interface capacity ||
|| String getMacAddress() || Return the mac address ||
|| void setMacAddress(String macAddress) || Set mac address. Throw error if it cannot be set ||
|| int getMtu() || Return MTU in bytes ||
|| void setMtu(int mtu) || Set MTU(specified in bytes) ||