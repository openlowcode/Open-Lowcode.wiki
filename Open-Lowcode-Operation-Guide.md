The following operation procedures are documented
* [Development Platform setup](#Development-Platform-setup)
* {Application Architecture](#Application-Architecture)

## Development Platform setup

## Application Architecture

Open Lowcode is a 3-tier application framework. The diagram below shows the architecture.
![Architecture Diagram](https://openlowcode.com/wp-content/uploads/2020/02/OpenLowcodeServerArchitecture.svg)
The application server requires the following components:
* **Mandatory**: a database server amongst supported databases;
* **Mandatory**: an inbound connection from clients (PCs of users) to the server;
* **Optional**: a SMTP mail server (to send mail notifications and invitations);
* **Optional**: a connection to enterprise LDAP to allow login with user enterprise password.