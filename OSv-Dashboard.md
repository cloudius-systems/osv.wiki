OSv Dashboard is a browser base UI pretension of the OSv and the virtual appliance status, visualizing the current system status in one place.
Dashboard includes (among others):
- Main tab with Memory, CPU Disk chart
![image](https://cloud.githubusercontent.com/assets/170200/4783138/60b97af0-5d19-11e4-844f-a64905ee0db3.png)
- Thread tab with interactive visualization of thread status and thread usage.
  You can select and search for particular thread by name.
![image](https://cloud.githubusercontent.com/assets/170200/4783140/86b0cfe2-5d19-11e4-8f72-2c4f15eb3981.png)
- Trace tab, including a for each trace point frequency. Selection by name and search are available.
![image](https://cloud.githubusercontent.com/assets/170200/4783148/bdbc2824-5d19-11e4-8993-892c945891dc.png)
- JVM tab present basic JVM information like memory and GC, for the cases the Virtual Appliance is java base.
![image](https://cloud.githubusercontent.com/assets/170200/4783152/d771fbd6-5d19-11e4-9f14-66c9554471e7.png)
- Virtual Appliance tab present information relevant to the particular appliance.
  Tabs for Cassandra and Tomcat are currently  available, with more too come.
![image](https://cloud.githubusercontent.com/assets/170200/4783162/72499088-5d1a-11e4-9cf3-1719efeea430.png)
- Swagger-UI for REST API interaction is still available, now as part of the bigger dashboard.
![image](https://cloud.githubusercontent.com/assets/170200/4783164/91ba5f6a-5d1a-11e4-9491-ec6d4de8932c.png)

To build the dashboard, just includes httpserver in the module list
For example:
```
$ make -j 4 image=cassandra,httpserver
```
Once the appliance is running, the dashboard can be access via osv-ip:8000
