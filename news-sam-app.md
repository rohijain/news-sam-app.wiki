# Requirtements
## Functional
1. Two Rest APIs for Get And Post News.
2. A database to store the news Items.
3. Endpoint to be secured.
4. Each request to be logged and graphs should be available.
5. The code to be built in a CI/CD manner.
6. The web endpoint should have a custom domain name.

## Non Functional
1. Scalable and serverless
2. Should be able to handle peak loads and unpredictable traffic.

# Tech Stack
## Backend
1. **Lambda**: For event-based serverless execution.
2. **API Gateway**: For exposing Rest APIs.
3. **DynamoDb**: Scalable serverless DB to store NewsItems.

## Frontend 
{https://github.com/rohijain/NewsWebsite09}
1. S3 static website.

## Pipeline
1. **GitBucket**: Code source
2. **CodePipeline**: To build and deploy the code.
3. **Secret Manager**: To store secrets and passwords
4. **S3**: To store build objects.




