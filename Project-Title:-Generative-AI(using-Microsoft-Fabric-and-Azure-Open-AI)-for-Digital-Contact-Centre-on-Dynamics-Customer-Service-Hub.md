A Contact Centre solution using generative AI to summarize the interactions a customer is having with the agent. Does a sentiment analysis and prioritizes the customer requests for the contact center to action.

The project leverages Dynamics CRM customer service hub, Real time sentiment analysis of Microsoft Fabric and Azure Open AI to analyze the customer activities happening, summarizing them and then doing a sentiment analysis through Azure Cognitive services. It uses OpenAI gpt-3 and DALL-EW model to for summarizing texts and arriving at images based on generated text

![image](https://github.com/Sapgithub/Sapgithub/assets/18512015/f8c47844-27fc-447a-bf90-cf462101e321)

This is the final UI as how the solution is looking on the contact profile in D365 Customer Service Hub

**The below are the details of this solution:**

1. This is the time line data in Customer Service. The timeline shows for the customer Patrick Sands there are already lot of activities which has happened.The customer has done some phone calls discussing on a new opportunity and has confirmed for some orders to the agent. Also, there are some emails which have exchanged between the customer and the agent. The agent has also created some tasks for this customer.

2. All of this customer timeline data(mostly activities) are pushed into Microsoft Fabric event stream for real time analytics. Fabric dumps all of these data for this customer and also other customers into a lakehouse. Then there is a Service which runs on the lakehouse exposed Sql endpoints , fetches the data and then calls OpenAI GPT-3 model and DALL-E model to do a generative summary for what is happening on the customer profile. The generative summary is written to a delta lake table on the fabric lakehouse.Along with the generative summary, the service calls Open AI DALL-E model to generate an image out of the generated summary. All these are written to a delta lake table has all the timeline line summary of all customers grouped by each customer

3. Finally, an azure function and a logic app is written to fetch this delta lake table on lakehouse. This exposes a REST API endpoint which is wrapped over an azure API management layer and finally called through a custom connector in power platform. THe customer connect hooks up to the end point and responds back with the generative summary. Also, Azure cognitive services are called over a power automate to return the sentiment of the customer based on the generated summary and also the localized text based on the customer address details.

4. All these information are stored in Data verse and then exposed on the contact profile in the Genrative AI tab on the form.
