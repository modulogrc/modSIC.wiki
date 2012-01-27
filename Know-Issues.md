# Common Issues and Warnings:
There are some issues with the way modSIC remotely executes assessments that can be fixed in a few simple steps.

***

## Known Issues for Windows Target Machines:
### 1. Error authenticating on Target Machines
During WMI connection between modSIC Service and the target machine, an error similar to the one for invalid credentials may be displayed.

```
Error

[WMIConnectionProvider] - Error while trying to connect to '10.1.0.190': Invalid Credentials 
(domain = / username = username FullyQualified: '.\username
```

Some default Windows installations do not set a value for the _Network security: LAN Manager authentication level policy_.

For modSIC Service to be able to collect different Windows targets (based on different authentication methods), the WMI service should be able to select the correct way to make a handshake according to the Windows target machine's version/configurations.

The basic solution is to set an appropriate value for this policy key in the modSIC Service machine. Using high-privilege credentials, execute the command below (or click Local Security Policy under Administrative Tools):

```
secpol.msc /s
```

Under Security Settings, go to Local Policies, Security Options, and then click _Network security: LAN Manager authentication level policy_.

 ![Local Policies](http://www.modsic.org/images/issues/policy_ntlmv2-1.jpg)

If this policy has not yet been defined, right-click it and select Properties. In the Local Security Setting tab, select a very adaptive method in order to connect to the remote Windows OS asset.

![Configuring policy](http://www.modsic.org/images/issues/policy_ntlmv2-3.jpg)

For example: _Send LM & NTLM - use NTLMv2 session security if negotiated_. After the value is set you must update the policy by restarting the modSIC Service machine or executing the command below:

 
```
gpupdate /force
```


 ![gpupdate](http://www.modsic.org/images/issues/policy_ntlmv2-2.jpg)

This way modSIC can negotiate with different types of Windows machines.


***


### 2. Trying to run an assessment on the same host where modSIC is installed

We strongly recommend not performing assessments on the same host where modSIC is installed. A number of objects can be collected, but there is an issue with WMI queries that do not work properly on loopback connections.
Depending on your OVAL Definitions, you may receive the error message below in this scenario:

![Loopback assessment](http://www.modsic.org/images/issues/loopback%20_connection.png)

modSIC Service was developed to do remote assessments. If the server where modSIC is installed has been included in the scope of analysis, a separate collector server with modSIC installed or some other OVAL interpreter must be used.





***


## Known Issues for Unix Target Machines:

***

## Known Issues for Cisco iOS Target Machines:

***

 
