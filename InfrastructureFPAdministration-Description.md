**InfrastructureFPAdministration Description**


One copy of "**IFPAdmin**" service a part of "**InfrastructureFPAdministration**" subsystem should exist in the whole "**InfrastructureFP**" environment, which can be installed on single physical server (OS) in single execution mode or on physical high available server (OS) cluster in cluster execution mode. The goal of "**IFPAdmin**" service is to provide administration and management application interface for whole "**InfrastructureFP**" environment (services, agents, users, access control lists, flows, so on). The "**IFPAdmin**" service is a central and responsible (critical) service in whole "**InfrastructureFP**" environment. 

The basic user desktop GUI client console application "**IFPAdCon**" for "**IFPAdmin**" service should de developed (JAVA/.NET) for configuration, administration, management proposes. However, it is not restricted to develop WEB application "**IFPAdWEB**" which should duplicate full functionality for "**IFPAdCon**" desktop console application in "**InfrastructureFP**" environment configuration, administration, management.

Communication interface at "**IFPAdmin**" service side should be provided over TCP/IP protocol using Server or Client/Server ssl/tls authentication in conjunction with user authentication to local "**InfrastructureFPAdministration**"   authentication provider, or local OS authentication provider, or LDAP authentication provider. (It is subject to take a decision to implement another authentication provider, like Social Networks). However it is required to leave possibility to use unsecured (clear data) communication between specified "**InfrastructureFPAdministration**" subsystem's components  for debugging and issue sorting proposes. It is decided to use support for as many as possible known SGBDs (MySQL, PostrigeSQL, MSSQL, Oracle, so on...) for whole "**InfrastructureFP**" environment metadata and data. In result, it is desided to use common SQL DDL and SQL DML instruction manager to work with SGBDs. For this propose we will use ORM *Hibernate*.

See below diagram for "**InfrastructureFPAdministration**" subsystem:

