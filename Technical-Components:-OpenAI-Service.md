# OpenAI service to generative summary and image from lakehouse

## Open AI service:
![image](https://github.com/Sapgithub/Sapgithub/assets/18512015/93c77fc0-e54b-4e99-83e5-381358994bc8)

1. This service reads from the lakehouse delta table the activities data
2. It uses .NET Sql Client to run queries on the exposed lakehouse sql end point. This query groups by customer profiles and generates summarized data by using OpenAI Gpt-3.5-turbo model
3. After the generative summarized activity is generated it again calls OpenAI Dall-E model to generate images on the summarized text. So OpenAI returns an unique image of what is happening on the customer profile
4. Finally after the image and generative summary is generated it pushes the entire JSON stream to another event stream in Fabric. This event stream wouyld now have the unique Dynamics customer record Id, customer name, generated summary, DALL-E image retuned URL.