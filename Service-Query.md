# This page describes the ServiceQuery API

# ServiceQuery

### ***package*** - net.es.lookup.queries.network

### *extends* [Query](https://code.google.com/p/simple-lookup-service/wiki/Query)

The Service Query is used to describe a network service. It extends the parent "Query". The constructor and methods exposed are described below:

**Constructor**
|| ServiceQuery() || Call the parent's constructor with the type set to "service" ||

**Methods**
|| List getServiceName() || Return service name ||
|| void setServiceName(List serviceName) || Set the service name. Throw error if it cannot be set (If List is empty or null, etc) ||
|| List getServiceVersion() || Return service version ||
|| void setServiceVersion(List serviceVersion) || Set service version. Throw error if it cannot be set ||
|| List getServiceType() || Return service type ||
|| void setServiceType(List serviceType) || Set service type. Throw error if it cannot be set ||
|| List getServiceLocator() || Return list of service locators ||
|| void setServiceLocator(List serviceLocator) || Set service locators. Throw error if it cannot be set ||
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
|| List getHost() || Return host id Query on which service runs ||
|| void setHost(List host) || Set host id Query. Throw error if it cannot be set ||

**Overridden methods**
||void setRecordType (List types)||Throw an exception to prevent the user from using this method||||