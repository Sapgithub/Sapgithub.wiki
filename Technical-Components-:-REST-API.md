# Build a REST API service to be consumed by clients

## REST API Service:
![image](https://github.com/Sapgithub/Sapgithub/assets/18512015/fdf6c372-fc47-451b-ba58-8879a9b20d86)

### Azure Function App

1. This is an Azure function app which exposes the fabric delta table created above as a REST service
2. This Azure function app has 2 azure functions:
  * **GenerateFeedback **- This function would return the genrative summary and image data for all customer. Could be consumed over a canvas app where we want to show the gnerative data for all customers in a gallery
* **GenerateFeedbackById **- This function would return the generative summary of one particular customer. It expect the dynamics contact guid as a parameter in the body of the request. This guid is already stored in the delta lake table. This could be used while we want to show the generative data for one particular contact on a model driven app Dynamics contact form

### Logic App 
1. The REST API is also built over a logic app interface:
2. The logic app has 2 HTTP endpoints:
* **feedbackresponse** - This logic app would return the genrative summary and image data for all customer. Could be consumed over a canvas app where we want to show the gnerative data for all customers in a gallery
![image](https://github.com/Sapgithub/Sapgithub/assets/18512015/1450b4ea-13c6-424e-8298-2d976b3ab7d8)
* **feedbackresponseById** - This logic app would return the generative summary of one particular customer. It expect the dynamics contact guid as a parameter in the body of the request. This guid is already stored in the delta lake table. This could be used while we want to show the generative data for one particular contact on a model driven app Dynamics contact form
![image](https://github.com/Sapgithub/Sapgithub/assets/18512015/c9827883-2c83-4975-8792-2486846249c9)

### Azure API Management
Finally all these above HTTP connector endpoints are secured through an Azure API layer and is available for any client to be consumed. The API gateway endpoint is used over a customer connector in power platform and the custom connector is called through a power automate to update the contact profile in Dynamics with generative fabric data
![image](https://github.com/Sapgithub/Sapgithub/assets/18512015/da89b8c3-ad87-4444-ad94-3142f13b1854)

### Power Automate and custom connector
Custom connector is built in power platform to consume the API gateway endpoints. The 2 API's is exposed through a POST endpoint on the custom connector. The power automate flow below uses the API's to get the data and also queries OpenAI sentiment and localized text endpoints to receive the sentiment score and the text convert to the contact local language. All of this are written back on the contact profile in Dynamics for reference.

![image](https://github.com/Sapgithub/Sapgithub/assets/18512015/c87f9672-4a93-4e10-b967-0ec299d4509b)



