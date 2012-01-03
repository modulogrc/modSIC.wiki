# Target machines Configuration


## Draft!

In order to modSIC make a remote assessment on those systems the following configurations should be done.

### For Windows
Enable WMI (Windows Management Instrumentation)
Start the RPC service and open the necessary ports for this service abd the SMB.
(http://www.poweradmin.com/help/enableWMI.aspx)


### For Unix
Configure SSH Service Daemon to listen at port 22
Configure the SSH Service to accept a connections made by a user with high privilegies in order to make the assessment.

### For Cisco iOS
Configure Telnet Service to listen at port 23.

### SQL Database Services:
Allow remote TCP connections in order to the driver installed in the modSIC machine connect.

