# This page describes the ServiceRecord API

# ServiceRecord

### ***package*** - net.es.lookup.records.network

### *extends* [Record](https://code.google.com/p/simple-lookup-service/wiki/Record)

The Service Record is used to describe a network service. It extends the parent "Record". The constructor and methods exposed are described below:

**Constructor**
|| ServiceRecord() || Call the parent's constructor with the type set to "service" ||

**Methods**
|| String getServiceName() || Return service name ||
|| void setServiceName(String serviceName) || Set the service name. Throw error if it cannot be set (If string is empty or null, etc) ||
|| String getServiceVersion() || Return service version ||
|| void setServiceVersion(String serviceVersion) || Set service version. Throw error if it cannot be set ||
|| String getServiceType() || Return service type ||
|| void setServiceType(String serviceType) || Set service type. Throw error if it cannot be set ||
|| List getServiceLocator() || Return list of service locators ||
|| void setServiceLocator(List serviceLocator) || Set service locators. Throw error if it cannot be set ||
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
|| String getHost() || Return host id record on which service runs ||
|| void setHost(String host) || Set host id record. Throw error if it cannot be set ||