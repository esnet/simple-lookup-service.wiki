# This page describes the HostRecord API

# HostRecord

### ***package*** - net.es.lookup.records.network

### *extends* [Record](https://code.google.com/p/simple-lookup-service/wiki/Record)

The Host Record is used to describe a network host. It extends the parent "Record". The constructor and methods exposed are described below:

**Constructor**
|| HostRecord() || Call the parent's constructor with the type set to "host" ||

**Methods**
|| String getHostName() || Return Host name ||
|| void setHostName(String hostName) || Set the Host name. Throw error if it cannot be set (If string is empty or null, etc) ||
|| List getDomains() || Returns the list of DNS domains || 
|| void setDomains(List domains) || Set the list of DNS domains. Check if it is valid DNS ||
|| String getSiteName() || Return sitename ||
|| void setSiteName(String siteName) || Set sitename. Throw error if it cannot be set || 
|| String getCity() || Return city ||
|| void setCity(String city) || Set city. Throw error if it cannot be set ||
|| String getRegion() || Return region ||
|| void setRegion(String region) || Set region. Throw error if it cannot be set || 
|| String getCountry() || Return country ||
|| void setCountry(String country) || Set country. Throw error if it cannot be set ||
|| String getZipcode() || Return zipcode ||
|| void setZipcode(String zipcode) || Set zipcode. Throw error if it cannot be set ||
|| double getLatitude() || Return latitude as a double ||
|| void setLatitude(double latitude) || Set latitude. Check if it is within -90 to +90 else throw error.||
|| double getLongitude() || Return longitude as a double ||
|| void setLongitude(double longitude) || Set latitude. Check if it is within -180 to +180 else throw error.||
|| List getAdministrators() || Return list of administrator record ids||
|| void setAdministrators(List administrators) || Set list of admin record ids. Throw error if it cannot be set||
|| List getOSName() || Return list of os names||
|| void setOSName(List osname) || Set list of os names. Throw error if it cannot be set||
|| List getOSVersion() || Return list of os versions||
|| void setOSVersion(List osversion) || Set list of os versions. Throw error if it cannot be set||
|| List getOSKernel() || Return list of os kernel||
|| void setOSKernel(List oskernel) || Set list of os kernels. Throw error if it cannot be set||
|| long getHostMemory() || Return host memory||
|| void setHostMemory(long mem) || Set host memory in bytes. Throw error if it cannot be set||
|| long getHostProcessorSpeed() || Return host processor speed||
|| void setHostProcessorSpeed(int speed) || Set host processor speed. Throw error if it cannot be set||
|| long getHostProcessorCore() || Return number of cores||
|| void setHostProcessorCore(int core) || Set number of cores. Throw error if it cannot be set||
|| int getHostProcessorCount() || Return host processor count||
|| void setHostProcessorCount(int count) || Set host processor count. Throw error if it cannot be set||
|| List getInterfaces() || Return list of interface ids ||
|| void setInterfaces(List interfaces) || set list of interfaces. Throw error if it cannot be set ||
|| String getTcpCongestionAlgorithm() || return list of tcp congestion algorithm |||
|| void setTcpCongestionAlgorithm(String congestionAlg) || set congestion algorithm ||
|| int getSendTcpMaxBuffer() || Return the tcp max buffer value used for sending (net.core.wmem_max) ||
|| void setSendTcpMaxBuffer(int buf) || Set the tcp max buffer for sending||
|| int getReceiveTcpMaxBuffer() || Return the tcp max buffer value used for receiving (net.core.rmem_max) ||
|| void setReceiveTcpMaxBuffer(int buf) || Set the tcp max buffer for receiving||
|| int getSendTcpAutotuneMaxBuffer() || Return the tcp autotune max buffer value used for sending (net.ipv4.tcp_wmem) || 
|| void setSendTcpAutotuneMaxBuffer(int buf) || Set the tcp autotune max buffer for sending||
|| int getReceiveTcpAutotuneMaxBuffer() || Return the tcp autotune max buffer value used for receiving (net.ipv4.tcp_rmem) || 
|| void setReceiveTcpAutotuneMaxBuffer(int buf) || Set the tcp max buffer for receiving||
|| int getTcpMaxBackLog() || Return the tcp max backlog (net.core.netdev_max_backlog) ||
|| void setTcpMaxBackLog() || Set the tcp max backlog ||