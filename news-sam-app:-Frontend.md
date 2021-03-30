# Frontent
http://master3.account-0.aws-tests.skyworkz.nl/

## S3 static website
You can use Amazon S3 to host a static website. On a static website, individual webpages include static content. They might also contain client-side scripts.

## S3 vs Amplify
AWS Amplify is the fastest & easiest way to develop & deploy reliable & scalable mobile & web apps on AWS. AWS Amplify is a set of products & tools that enable mobile & frontend web developers to build & deploy secure, scalable full-stack applications, powered by AWS.

## Why not Amplify?
Although Amplify is the fastest way to deploy a Ui on AWS. It does suit the current requirement of not using the console. The first deployment of Amplify can only be triggered from the UI. 
https://aws.amazon.com/blogs/mobile/deploy-a-vuejs-app-with-aws-amplify-console-using-cloudformation/

## Endpoint security
Cross-origin resource sharing (CORS) lets you control how your REST API responds to cross-domain resource requests. 
For Example, http://master3.account-0.aws-tests.skyworkz.nl/ will be allow to make request to the backend while http://master.account-0.aws-tests.skyworkz.nl/ will not.

**TODO:**

Client-side SSL certificates can be used to verify that HTTP requests to your backend system are from API Gateway. For more information, see Generate and configure an SSL certificate for backend authentication.

AWS WAF can be used to protect your API Gateway API from common web exploits. For more information, see Using AWS WAF to protect your APIs.