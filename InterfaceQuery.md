This page describes the InterfaceQuery API

# InterfaceQuery

**package** - net.es.lookup.queries.network

**extends** [Query](https://code.google.com/p/simple-lookup-service/wiki/Query)

The Interface Query is used to describe a network Listerface. It extends the parent "Query". The constructor and methods exposed are described below:

**Constructor**  
`  InterfaceQuery() `-  -    Call the parent's constructor with the type set to "Interface"  

**Methods**  
`  List getInterfaceName() `-    Return Interface name   
`  void setInterfaceName(List InterfaceName) `-    Set the Interface name. Throw error if it cannot be set (If List is empty or null, etc)   
`  List getDomains() `-    Returns the list of DNS domains    
`  void setDomains(List domains) `-    Set the list of DNS domains. Check if it is valid DNS   
`  List getAddresses() `-    Return a list of InetAddresses   
`  void setAddresses(List addresses) `-    Set the address (list)   
`  List getSubnet() `-    Return subnet address as a List   
`  void setSubnet(List subnet) `-    Set subnet. Check format(xxx.xxx.xxx.xxx/yyy) before setting and throw error format is not right   
`  void setSubnet(InetAddress address, List mask) `-    Convert to List and then set subnet   
`  List getCapacity() `-    Return capacity of Listerface   
`  void setCapacity(int capacity) `-    Set the Interface capacity   
`  List getMacAddress() `-    Return the mac address   
`  void setMacAddress(List macAddress) `-    Set mac address. Throw error if it cannot be set   
`  List getMtu() `-    Return list of mtu   
`  void setMtu(List mtu) `-    Set the mtu list    

**Overridden methods**  
` void setRecordType (List types) `- Throw an exception to prevent the user from using this method  