(This is a growing list of items to be checked when doing a new release.)

When cutting a new rpm, check the following
* Update rpm number to the release number
* Build rpm 
* Sign rpm with perfsonar key
* Deploy on test host 
* Check rpm for the following:
      * Version number in rpm
      * New install rpm: Does the config file have default values (host:'localhost',port:8090)
      * Updating rpm: Is the rpm replacing the existing config file?(It must not replace. The default config file should be created as a separate file if a config file already exists)
* Push to yum repo
* Update Release notes
* Send email

  
