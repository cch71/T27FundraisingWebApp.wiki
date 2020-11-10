This is a cloud based server-less fundraising order system for Troop 27

# High Level Diagram
```
                           +------------+
                           |            |
         +-----------------+ Web Client +----------+
         |                 |            |          |
         |                 +------------+          |
         |                     |                   |
         |                     |                   |
   +-------------+    +-----------------+   +-------------+
   |             |    |                 |   |             |
   | AWS Amplify |    | AWS API Gateway +---+ AWS Cognito |
   |             |    |                 |   |             |
   +-------------+    +-----------------+   +-------------+
                              |
                        +------------+
                        |            |
                   +----+ AWS Lambda +----+
                   |    |            |    |
                   |    +------------+    |
                   |                      |
             +--------------+     +---------------+
             |              |     |               |
             | AWS DynamoDB |     | Google Sheets |
             |              |     |               |
             +--------------+     +---------------+
```
## Alternative
Both Google and Azure Clouds have equivalent replacements for each part of this that works similarly.  We are standardizing on AWS however it the need comes up to switch to a different provider then this should be fairly trivial

# Components
* Static website served from Amplify and pulled upon change from push to master of this repo
* Authentication will use JWT served up via the Cognito service which will also help keep unauthorized users from calling the API Gateway.
* AWS Lambda will be where the backend logic will live.  These will be Python3.8+ based code.
* The data will be stored in DynamoDB/Google Sheets 

