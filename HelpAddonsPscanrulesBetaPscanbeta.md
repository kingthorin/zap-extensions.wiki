# Passive Scan Rules - Beta #

The following beta quality passive scan rules are included in this add-on:

## Cookie Without SameSite Attribute ##

This reports any cookies that do not have the SameSite attribute or that do not have a recognised valid value for that attribute.

## Cross Domain Misconfiguration ##

Passively scan responses for Cross Domain MisConfigurations, which relax the Same Origin Policy in the web browser, for instance.
The current implementation looks at excessively permissive CORS headers.

## Information Disclosure: In URL ##

Attempts to identify the existence of sensitive details within the visited URIs themselves (this may include parameters, document names, directory names, etc.).

## Information Disclosure: Referrer ##

Identifies the existence of sensitive details within the the Referrer header field of HTTP requests (this may include parameters, document names, directory names, etc.).

## Information Disclosure: Suspicious Comments ##

Analyzes web content to identify comments which contain potentially sensitive details. Which may lead to further attack or exposure of unintended data.

## Server Leaks Information via "X-Powered-By" HTTP Response Header Field(s) ##

This checks response headers for the presence of X-Powered-By details.

## Servlet Parameter Pollution ##

Searches response content for HTML forms which fail to specify an action element. Version 3 of the Java Servlet spec calls for aggregation of query string and post data elements which may result in unintended handling of user controlled data. This may impact other frameworks and technologies as well. **Note:** This scan rule will only analyze responses on LOW Threshold.

## Timestamp Disclosure ##

A timestamp was disclosed by the application/web server.

## Username Hash Found ##

If any context contains defined users this scanner checks all responses for the presence of hashed values representing those usernames.

**Note:** If the Custom Payloads addon is installed you can add your own Username strings (payloads) in the Custom Payloads options panel. They will also be hashed and searched for in responses as they're passively scanned. Keep in mind that the greater the number of payloads the greater the amount of time needed to passively scan. (The default payloads are "Admin" and "admin".)


Discovery of any such value may represent an Insecure Direct Object Reference (IDOR) vulnerability. Alerts are only raised as informational items as further manual testing is required in order to confirm and assess impact.

## X-AspNet-Version Response Header Scanner ##

This checks response headers for the presence of X-AspNet-Version/X-AspNetMvc-Version details.

## X-Debug-Token Information Leak ##

This checks response headers for the presence of X-Debug-Token and X-Debug-Token-Link details. Which indicates the use/exposure of Symfony's Profiler. Symfony's Profiler provides access to a significant amount of information of interest to malicious individuals and Security Testers.