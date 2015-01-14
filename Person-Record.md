# This page describes the PersonRecord API

# PersonRecord

### ***package*** - net.es.lookup.records.directory

### *extends* [Record](https://code.google.com/p/simple-lookup-service/wiki/Record)

The Person Record is used to describe a network Person. It extends the parent "Record". The constructor and methods exposed are described below:

**Constructor**
|| PersonRecord() || Call the parent's constructor with the type set to "person" ||

**Methods**
|| String getPersonName() || Return Person name ||
|| void setPersonName(String PersonName) || Set the Person name. Throw error if it cannot be set (If string is empty or null, etc) ||
|| List getPersonEmails() || Returns the list of email addresses || 
|| void setPersonEmails(List emails) || Set the email addresses. Check format to see if it is valid email ||
|| List getPersonPhoneNumbers() || Returns the list of phone numbers || 
|| void setPersonPhoneNumbers(List phoneNumbers) || Set the phone Numbers. Check format (only numbers are allowed) ||
|| List getPersonOrganizations() || Returns the list of organizations to which the person belongs || 
|| void setPersonOrganizations(List org) || Set the organizations. ||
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