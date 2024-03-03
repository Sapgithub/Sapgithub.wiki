# This is the first job which process the activities in Dynamics to the Fabric event stream:

## Interaction Stream:

1. Give the Dynamics CRM user name and password and org URL in the App.config file
![image](https://github.com/Sapgithub/Sapgithub/assets/18512015/d9fa05af-b226-4862-a270-6dc7aeafabdd)

2. Run the project. It will extract all activities from Dynamics and will push the data to Fabric event stream. The fabric event stream destination is a delta table on the lakehouse

![image](https://github.com/Sapgithub/Sapgithub/assets/18512015/059d322f-d939-42a7-bb94-1a5b4295be2f)



