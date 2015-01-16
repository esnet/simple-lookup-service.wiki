This page describes the PersonQuery API

# PersonQuery

**package** - net.es.lookup.queries.directory

**extends** [Query](Query)  
The Person Query is used to describe a network Person. It extends the parent "Query". The constructor and methods exposed are described below:

**Constructor**  
`  PersonQuery() `-    Call the parent's constructor with the type set to "person"   

**Methods**  
`  List getPersonName() `-  -    Return Person name   
`  void setPersonName(List PersonName) `-  -    Set the Person name. Throw error if it cannot be set (If List is empty or null, etc)   
`  List getPersonEmails() `-  -    Returns the list of email addresses    
`  void setPersonEmails(List emails) `-    Set the email addresses. Check format to see if it is valid email   
`  List getPersonPhoneNumbers() `-    Returns the list of phone numbers    
`  void setPersonPhoneNumbers(List phoneNumbers) `-    Set the phone Numbers. Check format (only numbers are allowed)   
`  List getPersonOrganizations() `-    Returns the list of organizations to which the person belongs    
`  void setPersonOrganizations(List org) `-    Set the organizations.   
`  List getDomains() `-    Returns the list of DNS domains    
`  void setDomains(List domains) `-    Set the list of DNS domains. Check if it is valid DNS   
`  List getSiteName() `-    Return sitename   
`  void setSiteName(List siteName) `-    Set sitename. Throw error if it cannot be set    
`  List getCity() `-    Return city   
`  void setCity(List city) `-    Set city. Throw error if it cannot be set   
`  List getRegion() `-    Return region   
`  void setRegion(List region) `-    Set region. Throw error if it cannot be set    
`  List getCountry() `-    Return country   
`  void setCountry(List country) `-    Set country. Throw error if it cannot be set   
`  List getZipcode() `-    Return zipcode   
`  void setZipcode(List zipcode) `-    Set zipcode. Throw error if it cannot be set   
`  List getLatitude() `-    Return latitude as a List   
`  void setLatitude(List latitude) `-    Set latitude. Check if it is within -90 to +90 else throw error.  
`  List getLongitude() `-    Return longitude as a List   
`  void setLongitude(List longitude) `-    Set latitude. Check if it is within -180 to +180 else throw error.  

**Overridden methods**  
` void setRecordType (List types)` Accept if list has only "person" type else Throw an exception to prevent the user from using this method   