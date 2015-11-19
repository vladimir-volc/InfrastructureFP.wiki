**Welcome to the InfrastructureFP wiki!**

This project is meant for creation of IT system for automated management and analysis of IT infrastructure's events, processes, and data. 

The main requirements of IT system for automated management and analysis of IT infrastructure's events, processes, and data are as follows:

**1. Сross-platform support**

**2. High availability**

**3. High security**

**4. Distributivity and Flexibility**


**General system requirements** :

Based on main requirement "**4. Distributivity and Flexibility**" it is proposed to split system into four subsystems:

1. Subsystem for administration and management for all other subsystems in **InfrastructureFP** IT system (called **InfrastructureFPAdministration**).

2. Subsystem for whole IT infrastructure events (logs) collection and analysis in (called **InfrastructureFPEvents**).

3. Subsystem for whole IT infrastructure processes execution (like _.cmd_, _.bat_, _.sh_, _jcl_, _.sql_, and other scripts) (called **InfrastructureFPProcesses**).

4. Subsystem for data ETL (Extract, Transform, Load) and data transfer (called **InfrastructureFPData**).

See the following diagram for **InfrastructureFP** subsystem's dependences:

**InfrastructureFPAdministration** <- **InfrastructureFPEvents** <- **InfrastructureFPProcesses** <- **InfrastructureFPData**
