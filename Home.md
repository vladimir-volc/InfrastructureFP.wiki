**Welcome to the InfrastructureFP wiki!**

This project is meant for creation of IT system for automated management and analysis of IT infrastructure's events, processes, and data. 

The main requirements of IT system for automated management and analysis of IT infrastructure's events, processes, and data are as follows:

**1. Сross-platform support**

**2. High availability**

**3. High security**

**4. Distributivity and Flexibility**


**General system requirements notes** :

Based on main requirement "**1. Сross-platform support**" it is decided that common development and execution environment platform for **InfrastructureFP** project will be used JAVA (>= v1.7).

Based on main requirement "**1. Сross-platform support**" the **InfrastructureFP** IT system should have possibility to work with different SGBDs (MySql,  MariaSql, MSSQL, others) to store and process **InfrastructureFP** IT environment information.

Based on main requirement "**2. High availability**" all subsystems should have possibility to run (to be executed) as in single node mode, as in high available OS cluster mode.

Based on main requirement "**3. High security**" it is decided to use most secure technics for used processes (authentication, data transfer, so on...)

Based on main requirement "**4. Distributivity and Flexibility**" it is proposed to split the system into four subsystems:

 1. Subsystem for administration and management for all other subsystems in **InfrastructureFP** IT environment (called **InfrastructureFPAdministration**).

 2. Subsystem for whole IT infrastructure events (logs) collection and analysis (called **InfrastructureFPEvents**).

 3. Subsystem for whole IT infrastructure processes execution (like _.cmd_, _.bat_, _.sh_, _jcl_, _.sql_, and other scripts) (called **InfrastructureFPProcesses**).

 4. Subsystem for data ETL (Extract, Transform, Load) and data transfer (called **InfrastructureFPData**).

See the following diagram for **InfrastructureFP** subsystem's dependences:

**InfrastructureFPAdministration** <- **InfrastructureFPEvents** <- **InfrastructureFPProcesses** <- **InfrastructureFPData**

![diagram for InfrastructureFP subsystem's dependences](https://github.com/vladimir-volc/InfrastructureFP/blob/master/Documentation/Images/ServicesDependacy.png)

**High Level Project Plan**:

1. _Release 1_ should contain subsystems **InfrastructureFPAdministration**, **InfrastructureFPEvents**.

2. _Release 2_ should contain subsystems **InfrastructureFPAdministration**, **InfrastructureFPEvents**, **InfrastructureFPProcesses**.

3. _Release 3_ should contain subsystems **InfrastructureFPAdministration**, **InfrastructureFPEvents**, **InfrastructureFPProcesses**, **InfrastructureFPData**.