

Welcome to the AMT_TEAM04-Project_API wiki!


The following Project was created during the AMT 2022 course. The purpose of this project was to create our own 
API that an user can use for label detection and store data into some sort of container (in our case Amazon S3 buckets). The API connects then to a cloud service that will treat request. 
Once the result returned we can give it back to the user.
The API needed to be easily adapted so it can run on different cloud services (Amazon Rekognition, 
Google Cloud Vision ...) without impacting the user.
To do so we have 2 microservices (DataObject and LabelDetector) that will communicate with a main client via a REST API.

Keep in mind that at this point the app is still on development. And that not everything has been implemented perfectly yet.