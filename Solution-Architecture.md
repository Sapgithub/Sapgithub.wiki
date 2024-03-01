![image](https://github.com/Sapgithub/Sapgithub/assets/18512015/366907a2-c746-44c4-88c7-f005cb5dbd9a)

The full explanation for this architecture is as follows:

1. This is the first service which pulls all the activities for all customers(like email, phone calls, tasks etc) from Dynamics web api and push to Azure fabric event stream. Once the Event stream is created in fabric that exposes an endpoint which is consumed by the service to push Dynamics activities to Fabric event stream. This event stream dumps the activities to a delta lake on lakehouse.This service can be scheduled to push activities on a schedule like last 24 hours or 7 days
2. 