# Add-on Structure #

Add-ons allow you to dynamically add functionality to ZAP.

They can contain:
  * Extensions, ie code that includes a class which extends [Extension.java](https://github.com/zaproxy/zaproxy/blob/develop/src/org/parosproxy/paros/extension/Extension.java)
  * Active scan rules, which extend [AbstractPlugin.java](https://github.com/zaproxy/zaproxy/blob/develop/src/org/parosproxy/paros/core/scanner/AbstractPlugin.java)
  * Passive scan rules, which extend [PluginPassiveScanner.java](https://github.com/zaproxy/zaproxy/blob/develop/src/org/zaproxy/zap/extension/pscan/PluginPassiveScanner.java)
  * 'Raw' files (see below)
  * Help files, which must be under 'resources/help' and follow a standard structure (to be documented)
  * Libraries, which will be automatically loaded and must be under 'lib'

Add-ons have a standard naming convention:

  * _name_-_status_-_version_.zap

Where
  * _name_ is the last element of the add-on package name
  * _status_ is one or "alpha", "beta", "release"
  * _version_ is an integer which increments on each release

Add-ons are jar (zip) files and must contain a file called [ZapAddOn.xml](https://github.com/zaproxy/zap-extensions/blob/master/src/org/zaproxy/zap/extension/ZapAddOn.xml) at the top level.

This file defines the contents of the add-on and is used by ZAP to dynamically load and unload it.

### Raw Files ###
To include 'raw files' include them in a directory structure underneath a 'files' directory. Reference the files in the [ZapAddOn.xml](https://github.com/zaproxy/zap-extensions/blob/master/src/org/zaproxy/zap/extension/ZapAddOn.xml) file - these files will then be installed in the right places in the same directory structure under the users ZAP home directory.

See the [fuzzdb](https://github.com/zaproxy/zap-extensions/tree/master/src/org/zaproxy/zap/extension/fuzzdb) add-on for a good example.

### Building your add-on ###

You should use the 'build-addon' task in the relevant [build.xml](https://github.com/zaproxy/zap-extensions/blob/alpha/build/build.xml) file to create add-ons.

As long as your add-on is structured as above then you should just need to make the following changes (where _myaddon_ is the package name of your add-on):

Target: build-all add:
```
    <build-addon name="myaddon" />
```
New target:
```
    <target name="deploy-myaddon" description="deploy the myaddon extension">
        <build-deploy-addon name="myaddon" />
    </target>

```
Target: deploy-all add:
```
    <antcall target="deploy-myaddon"/>
```

You can then just use the 'deploy-myaddon' to build and deploy your add-on to your 'zaproxy' project.

You can also just use the 'build-all' target and then manually import your add-on into ZAP using the "File/Load Add-on file..." menu option, for example if you want to test your add-on with a version of ZAP that you have not built yourself. Your add-on will be under the 'build/zap-exts' directory.