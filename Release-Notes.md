## modSIC 1.8.5

* [Bug Fix] The modSIC probe that checks for the Cisco IOS version and its platform was fixed.

[***Click to download installer***](http://www.modsic.org/wp-content/uploads/2013/05/modSIC1.8.5.zip)

***

## modSIC 1.8.4

This week a new version of the modSIC Service was released with the following improvements:

1. Optimization of the logging process: errors when collecting System Information are audited.
2. Support for Behavior Singleline in filecontent_object without conflicting with Behavior Multiline.

Note: Modulo Risk Manager users must obtain and install the latest knowledge packages before using this version of modSIC.

[***Download the installer here***](http://www.modsic.org/wp-content/uploads/2013/04/modSIC1.8.4.zip)

***

## modSIC 1.8.3

* [Bug Fix] <auditeventpolicysubcategories_test> now collects the remote target properly. In the Windows target machine, enable the "Remote Registry" service and give the assessment user read-only permissions to the Hive Key: HKLM\security registry;
* [Bug Fix] NLog now is enabled, registering "error log level" events on f1.log file by default;
* [Bug Fix] Support for Cisco IOS users without requiring credentials for the ENABLE command;
* [Bug Fix] Fixed problems with Regex that limited the use of multiline behavior;
* [Bug Fix] Fixed some permission issues under <accesstoken_test>.

1. Changed the SharpSSH by the SSH.NET to support many different cipher algorithms;
2. Tested against Windows 8 target machines. It's important to allow the assessment user to run remote WMI queries (disabled by default on Windows 8).

**Attention!** github is no longer supporting the binary downloads section. From now on, all modSIC installation packages will be available at modsic.org. 
[**Download the binary file here**](http://www.modsic.org/wp-content/uploads/2013/04/modSIC1.8.3.zip)


***

## modSIC 1.7.4

* [Bug Fix] Add treatment for state referencing a variable with multiple values. Now, a test that reference a state that point to a variable with multiple values will be answered as unknown.
* Added Release Notes file.


***

## modSIC 1.7.3

*  Now, modSIC will restart a collection that is taking too long;
*  An nlog.config file was added to the installer, enabling verbose logging;
*  Treatment was developed for a certificate in which the private key could not be obtained;


***

## modSIC 1.7.2

* A number of bug were fixed;
* new feature to select an especific SSH port for assessments in Unix family machines;

Download the binary files at github repository.


***

## modSIC v1.7

* New graphical user interface for simple assessments;
* Support for external variables in the modSIC GUI;
* modSIC formats OVAL Results in an HTML file;
* Installer now provides a set of sample OVAL Definitions;
* New option in the installer to use a certificate for test purposes (only);
* New connector for .NET client applications;
* A number of bugs were fixed;


***

## modSIC 1.7 Beta 2

* It fixes a bug in Windows file.content.test pattern match process.

Download it at Codeplex