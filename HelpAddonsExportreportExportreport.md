# Export Report Version 2 #

Report Export module that allows users to customize content and export in a desired format.

 *  Created by [JordanGS][].
 *  Minimum Supported Version: Weekly Release ZAP\_D-2016-09-05
 *  Project on [GitHub][]. You can also find a .zip of the minimum supported release in the zap-download folder.
 *  Supported and incorporated in the [Official OWASP Zed Attack Proxy Jenkins Plugin][].

## Table of Contents ##

 *  ZAP UI
 *  Command Line
 *  API Calls

--------------------

## ZAP UI ##

#### Source Info ####

User entered and automatically retrieve data relevant to the report. Hover over each field in the extension for tool tip.

 *  Title - Defaults to Session Name
 *  By
 *  For
 *  Scan Date - User entered date of AScan, defaults to current date-time
 *  Report Date - Defaults to current date-time
 *  Scan Version - Placeholder for future
 *  Report Version - Defaults to current version of ZAP tool

#### Version 2 UI ####

 *  ![Source Info][]


#### Alert Severity ####

Include/Exclude Alerts by Severity.

#### Included by Default ####

 *  High
 *  Medium
 *  Low
 *  Informational

#### Version 2 UI ####

 *  ![Source Info][Source Info 1]


#### Alert Details ####

Include/Exclude Details of each Alert.

#### Included by Default ####

 *  CWE ID
 *  WASC ID
 *  Description
 *  Other Info
 *  Solution
 *  Reference

#### Excluded by Default ####

 *  Request Header
 *  Response Header
 *  Request Body
 *  Response Body

#### Version 2 UI ####

 *  ![Source Info][Source Info 2]

--------------------

#### File Chooser Dialog ####

The dialog only shows folders and accepted file types. The 'Files of Type' drop down list will filter to show only folders and files of the specified extension.

#### Currently Available ####

 *  ASCII 1.0 Strict Compliant XHTML Files (.xhtml ![XHTML Icon][])
 *  XML Files (.xml ![XML Icon][])
 *  JSON Files (.json ![JSON Icon][])

#### Future Milestone ####

 *  Bootstrap HTML Files(.bootstrap.html ![BOOTSTRAP Icon][])
 *  PDF Documents (.pdf ![PDF Icon][])
 *  Google Documents (.doc ![DOC Icon][])

#### Version 2 UI ####

 *  Show all accepted files
    
    ![Source Info][Source Info 3]
    
 *  List of accepted file formats
    
    ![Source Info][Source Info 4]
    
 *  Filter by a specific file format
    
    ![Source Info][Source Info 5]

--------------------

## Command Line ##

The extension can be run from the command line as well and requires the following arguments to be passed in to generate a report.

#### OWASP ZAP Command Line Options ####

 *  **-session**: Opens the given session after starting ZAP
 *  **-cmd**: Runs ZAP 'inline', ie without starting the UI or a daemon

See the [Wiki][] for more details on the natively supported command line options.

#### Export Report Extension Command Line Options ####

--------------------
 *  **-export\_report**:
    
     *  **Description:**
        
         *  Saves to the specified file after loading the given session.
     *  **Currently Available**
        
         *  ASCII 1.0 Strict Compliant XHTML Files (.xhtml ![XHTML Icon][])
         *  XML Files (.xml ![XML Icon][])
         *  JSON Files (.json ![JSON Icon][])
     *  **Future Milestone**
        
         *  Bootstrap HTML Files(.bootstrap.html ![BOOTSTRAP Icon][])
         *  PDF Documents (.pdf ![PDF Icon][])
         *  Google Documents (.doc ![DOC Icon][])

--------------------
 *  **-source\_info**:
    
     *  **Description:**
        
         *  Specifies the following details of the report:
            1.  Title
            2.  By
            3.  For
            4.  Scan Date
            5.  Report Date
            6.  Scan Ver
            7.  Report Ver
            8.  Description
     *  **Example:**
        
         *  \-source\_info "Vulnerability Report of MyApp.com;JordanGS;Lost Souls;August 15, 2016;August 18, 2016;ZAP\_D-2016-08-15;ZAP\_D-2016-08-15;Lorem ipsum dolor sit amet, pri corpora ancillae adolescens in. Ea usu atomorum tincidunt, ne munere regione has. Ne sea summo tation, et sed nibh nostrum singulis. Nec causae viderer discere eu."
     *  **Validation:**
        
         *  Content is unchecked, can enter empty fields if you wish, only condition is that all 8 items are in the list.
        
--------------------
 *  **-alert\_severity**:
    
     *  **Description:**
        
         *  Specifies which alert severities will be included in the report:
            1.  High
            2.  Medium
            3.  Low
            4.  Informational
     *  **Input format:**
        
         *  Only accepts a string list with ';' delimiter
     *  **Input restriction:**
        
         *  Only accepts 't' and 'f' for each item in the list
     *  **Example:**
        
         *  \-alert\_severity "t;t;f;t"
     *  **Explanation:**
        
         *  In the above example, only High, Medium and Informational Alerts will be included in the generated report.
     *  **Validation:**
        
         *  Validation: Content is validated to be either 't' or 'f' and that all 4 items are in the list.
        
--------------------
 *  **-alert\_details**:
    
     *  **Description:**
        
         *  Specifies which alert details will be included in the report:
            1.  CWE ID
            2.  WASC ID
            3.  Description
            4.  Other Info
            5.  Solution
            6.  Reference
            7.  Request Header
            8.  Response Header
            9.  Request Body
            10. Response Body

     *  **Input format:**
        
         *  Only accepts a string list with ';' delimiter
     *  **Input restriction:**
        
         *  Only accepts 't' and 'f' for each item in the list
     *  **Example:**
        
         *  \-alert\_details "t;t;t;t;t;t;f;f;f;f"
     *  **Explanation:**
        
         *  In the above example, only CWE ID, WASC ID, Description, Other Info, Solution and Reference Alert Details will be included in the generated report.
     *  **Validation:**
        
         *  Content is validated to be either 't' or 'f' and that all 10 items are in the list.

--------------------

#### Putting it all together! (Windows) ####

  1.  Open a command prompt
  2.  Navigate to location where the zap.bat file is located
  3.  execute the following:
     *  zap.bat **-export\_report** "/path/to/save/report.xhtml" **-source\_info** "Vulnerability Report of MyApp.com;JordanGS;Lost Souls;August 15, 2016;August 18, 2016;ZAP\_D-2016-08-15;ZAP\_D-2016-08-15;Lorem ipsum dolor sit amet, pri corpora ancillae adolescens in. Ea usu atomorum tincidunt, ne munere regione has. Ne sea summo tation, et sed nibh nostrum singulis. Nec causae viderer discere eu." **-alert\_severity** "t;t;f;t" **-alert\_details** "t;t;t;t;t;t;f;f;f;f" **-session** "/path/to/existing/session" **-cmd**

--------------------

## API Calls ##

The extension can be accessed with API calls and requires the following arguments to be passed in to generate a report.

The restrictions are the same as those for Command Line above.

#### Usage Example: ####

```Java
Map<String, String> map = new HashMap<String, String>();
String API_KEY = "ZAPROXY-PLUGIN"
String absolutePath = "/path/to/save/report.xhtml";
String extension = "xhtml";
String sourceDetails = "Vulnerability Report of MyApp.com;JordanGS;Lost Souls;" +
    "August 15, 2016;August 18, 2016;ZAP_D-2016-08-15;ZAP_D-2016-08-15;" + 
    "Lorem ipsum dolor sit amet, pri corpora ancillae adolescens in. Ea " + 
    "usu atomorum tincidunt, ne munere regione has. Ne sea summo tation, " +
    "et sed nibh nostrum singulis. Nec causae viderer discere eu.";
String alertSeverity = "t;t;f;t";
String alertDetails = "t;t;t;t;t;t;f;f;f;f";

map.put("apikey", API_KEY);

// String representing the absolute path to save destination for the report
map.put("absolutePath", absolutePath)

// String representing the extension of the report
map.put("fileExtension", extension);

// String separated by ; for each entry
map.put("sourceDetails", sourceDetails);

// String separated by ; for each entry
map.put("alertSeverity", alertSeverity);

//String separated by ; for each entry
map.put("alertDetails", alertDetails);

ApiResponseElement val = (ApiResponseElement) clientApi.callApi("exportreport", "action", "generate", map);
```


[JordanGS]: https://github.com/JordanGS
[GitHub]: https://github.com/JordanGS/workspace
[Official OWASP Zed Attack Proxy Jenkins Plugin]: https://wiki.jenkins-ci.org/display/JENKINS/zap+plugin
[Source Info]: https://github.com/zaproxy/zap-extensions/wiki/images/SourceInfo.png
[Source Info 1]: https://github.com/zaproxy/zap-extensions/wiki/images/AlertSeverity.png
[Source Info 2]: https://github.com/zaproxy/zap-extensions/wiki/images/Alert%20Details.png
[XHTML Icon]: https://github.com/zaproxy/zap-extensions/wiki/images/html.png
[XML Icon]: https://github.com/zaproxy/zap-extensions/wiki/images/xml.png
[JSON Icon]: https://github.com/zaproxy/zap-extensions/wiki/images/json.png
[BOOTSTRAP Icon]: https://github.com/zaproxy/zap-extensions/wiki/images/bootstrap.png
[PDF Icon]: https://github.com/zaproxy/zap-extensions/wiki/images/pdf.png
[DOC Icon]: https://github.com/zaproxy/zap-extensions/wiki/images/doc.png
[Source Info 3]: https://github.com/zaproxy/zap-extensions/wiki/images/FileChooser.png
[Source Info 4]: https://github.com/zaproxy/zap-extensions/wiki/images/FileChooserChoices.png
[Source Info 5]: https://github.com/zaproxy/zap-extensions/wiki/images/FileChooserFilter.png
[Wiki]: https://github.com/zaproxy/zap-core-help/wiki/HelpCmdline