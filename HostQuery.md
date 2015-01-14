# This page describes the HostQuery API

# HostQuery

### ***package*** - net.es.lookup.queries.network

### *extends* [Query](https://code.google.com/p/simple-lookup-service/wiki/Query)

The Host Query is used to describe a network host. It extends the parent "Query". The constructor and methods exposed are described below:

**Constructor**
|| HostQuery() || Call the parent's constructor with the type set to "host" ||

**Methods**
|| List getHostName() || Return Host name ||
|| void setHostName(List hostName) || Set the Host name. Throw error if it cannot be set (If List is empty or null, etc) ||
|| List getDomains() || Returns the list of DNS domains || 
|| void setDomains(List domains) || Set the list of DNS domains. Check if it is valid DNS ||
|| List getSiteName() || Return sitename ||
|| void setSiteName(List siteName) || Set sitename. Throw error if it cannot be set || 
|| List getCity() || Return city ||
|| void setCity(List city) || Set city. Throw error if it cannot be set ||
|| List getRegion() || Return region ||
|| void setRegion(List region) || Set region. Throw error if it cannot be set || 
|| List getCountry() || Return country ||
|| void setCountry(List country) || Set country. Throw error if it cannot be set ||
|| List getZipcode() || Return zipcode ||
|| void setZipcode(List zipcode) || Set zipcode. Throw error if it cannot be set ||
|| double getLatitude() || Return latitude as a double ||
|| void setLatitude(double latitude) || Set latitude. Check if it is within -90 to +90 else throw error.||
|| double getLongitude() || Return longitude as a double ||
|| void setLongitude(double longitude) || Set latitude. Check if it is within -180 to +180 else throw error.||
|| List getAdministrators() || Return list of administrator Query ids||
|| void setAdministrators(List administrators) || Set list of admin Query ids. Throw error if it cannot be set||
|| List getOSName() || Return list of os names||
|| void setOSName(List osname) || Set list of os names. Throw error if it cannot be set||
|| List getOSVersion() || Return list of os versions||
|| void setOSVersion(List osversion) || Set list of os versions. Throw error if it cannot be set||
|| List getOSKernel() || Return list of os kernel||
|| void setOSKernel(List oskernel) || Set list of os kernels. Throw error if it cannot be set||
|| long getHostMemory() || Return host memory||
|| void setHostMemory(long mem) || Set host memory in bytes. Throw error if it cannot be set||
|| long getHostProcessorSpeed() || Return host processor speed||
|| void setHostProcessorSpeed(List speed) || Set host processor speed. Throw error if it cannot be set||
|| long getHostProcessorCore() || Return number of cores||
|| void setHostProcessorCore(List core) || Set number of cores. Throw error if it cannot be set||
|| List getHostProcessorCount() || Return host processor count||
|| void setHostProcessorCount(List count) || Set host processor count. Throw error if it cannot be set||
|| List getInterfaces() || Return list of Interface ids ||
|| void setInterfaces(List Interfaces) || set list of Interfaces. Throw error if it cannot be set ||
|| List getTcpCongestionAlgorithm() || return list of tcp congestion algorithm |||
|| void setTcpCongestionAlgorithm(List congestionAlg) || set congestion algorithm ||
|| List getSendTcpMaxBuffer() || Return the tcp max buffer value used for sending (net.core.wmem_max) ||
|| void setSendTcpMaxBuffer(List buf) || Set the tcp max buffer for sending||
|| List getReceiveTcpMaxBuffer() || Return the tcp max buffer value used for receiving (net.core.rmem_max) ||
|| void setReceiveTcpMaxBuffer(List buf) || Set the tcp max buffer for receiving||
|| List getSendTcpAutotuneMaxBuffer() || Return the tcp autotune max buffer value used for sending (net.ipv4.tcp_wmem) || 
|| void setSendTcpAutotuneMaxBuffer(List buf) || Set the tcp autotune max buffer for sending||
|| List getReceiveTcpAutotuneMaxBuffer() || Return the tcp autotune max buffer value used for receiving (net.ipv4.tcp_rmem) || 
|| void setReceiveTcpAutotuneMaxBuffer(List buf) || Set the tcp max buffer for receiving||
|| List getTcpMaxBackLog() || Return the tcp max backlog (net.core.netdev_max_backlog) ||
|| void setTcpMaxBackLog() || Set the tcp max backlog ||

**Overridden methods**
||void setRecordType (List types)||Throw an exception to prevent the user from using this method||