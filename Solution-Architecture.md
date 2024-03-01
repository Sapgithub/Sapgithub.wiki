![image](https://github.com/Sapgithub/Sapgithub/assets/18512015/366907a2-c746-44c4-88c7-f005cb5dbd9a)

The full explanation for this architecture is as follows:

1. This is the first service which pulls all the activities for all customers(like email, phone calls, tasks etc) from Dynamics web api and push to Azure fabric event stream. Once the Event stream is created in fabric that exposes an endpoint which is consumed by the service to push Dynamics activities to Fabric event stream. This event stream dumps the activities to a delta lake on lakehouse.This service can be scheduled to push activities on a schedule like last 24 hours or 7 days
2. Fabric Real time event stream reads the input events from the Dynamics app service
3. Fabric pipeline writes the real time events to the delta lake table in lakehouse
4. Hosted service connects to the lake house sql endpoint to retrieve the data and use the OpenAI service to generate the summary prompts and DALLE images. This uses sql adapater on a .NET code. 
5.The service would then generate summaries of customer interactions in 30 words group by each customer and generate contextual image data and write to a delta lake table in lakehouse
6. At the end of it I have an Azure function to prepare a REST API service which could be consumed by any client. Also, I have built a logic app HTTP connector.The azure function code is also shared in the repo
7.The HTTP end point is wrapped over a Azure API management layer with necessary security protocols. This APIM endpoint is then used over a custom connector in power platform. The idea of using custom connector is we can have this consumed over a power automate flow on any model driven app, canvas app etc. Here I am consuming it on the OOB customer service hub model driven app through a power automate. The power automate return response is feedback generative summary from GPT-3 model and the DALL-E image URL.
8.The power automate is also used to poll to Azure Cognitive services to get the sentiment analysis data and the localized text which is written back on the contact profile in Dynamics.
9. All this are finally written on the contact profile in Dynamics through power automate flow.

Subsequent sections would explain the code flow...
