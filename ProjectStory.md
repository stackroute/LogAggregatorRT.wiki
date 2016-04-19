### Functional features, which have to be built 
1. Provide support for multi-tenancy - multiple customers logging to same app, but each of them getting access to only the data they have subscribed to and having access to, as well ensuring change in subscribed data of one customer is not impacting the other customers.

2. Process (aggregate) live data stream to analyze for detecting events and patterns, over a specific time window and against historic data 

3. Implement watch list definition & saving, execution, displaying 

4. Implement Authoring of streams & their meta data, dimensions & measures

5. Implement management console to monitor

6. Implement customer dashboard to display operational intelligence and other useful information, which they can share with other user/customers

7. Processing of streams in distributed way for auto scaling with dynamic provisioning of processing nodes 

8. //TBD & many more coming as clarity improves


### How will you demonstrate the app
1. Configure (define & save) a data source & streams for an organization using management console
2. Display intelligence information as graphs and other artifacts on a dashboard
3. Configure a time window and instantly start showing analysis of the time windows against historic data and slide the time windows 

	Eg: configure analysis for a specific pattern in time window T1 (T0 to T10), at end of T10, show the analysis results automatically or in real time and create a new time window T2 (for same T0 to T10 frequency)
4. //TBD & will elaborate as clarity improves
