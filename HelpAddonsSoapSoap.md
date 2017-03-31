# SOAP Scanner #

This add-on imports and scans WSDL files containing SOAP endpoints.

## Importing ##

The add-on will automatically detect any SOAP definitions and spider them as long as they are in scope.

2 menu items are also added to the Tools menu:

 *  Import a WSDL file from local file system
 *  Import a WSDL file from a URL

These operations are also available via the API.

## Scanning ##

The scans rules added by this add-on are:

 *  Action Spoofing : [http://www.ws-attacks.org/index.php/SOAPAction\_Spoofing][http_www.ws-attacks.org_index.php_SOAPAction_Spoofing]
 *  XML Injection : [http://www.ws-attacks.org/index.php/XML\_Injection][http_www.ws-attacks.org_index.php_XML_Injection]


[http_www.ws-attacks.org_index.php_SOAPAction_Spoofing]: http://www.ws-attacks.org/index.php/SOAPAction_Spoofing
[http_www.ws-attacks.org_index.php_XML_Injection]: http://www.ws-attacks.org/index.php/XML_Injection