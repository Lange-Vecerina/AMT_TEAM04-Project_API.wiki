

## UML

The following UML has been given after some reflection at the start of the project.
Keep in mind that at this point we are only at a part 02 of the project (Work in progress)
So not all functionalities have been implemented yet. For example in part 03 we will deploy on AWS and the Main will have its own public API for a client to use


![amt-uml-diagram](https://user-images.githubusercontent.com/45587342/209365444-a0dcec50-8fb8-471f-b342-7a673b011588.png)


## Sequence Diagram

The following Sequence Diagram has been given after some reflection at the start of the project.

![amt-sequence-diagram](https://user-images.githubusercontent.com/45587342/209365170-6c0ea305-f0f2-4d0f-867c-a2030c84830a.png)


## Project File architecture

### Label Detector Microservice

### Data Object Microservice

### Main

![image](https://user-images.githubusercontent.com/45587342/200819487-9a290e1f-2691-43d9-a54e-4a8795ae7314.png)


***/docs :*** Contains a generated javadoc

***/client :*** Contains everything of the AWS client (login with the credentials and so on...)

***/helpers :*** Contains Helper implementation for managing buckets, label detectors and so on...

***/helpers/data_object :*** Helpers to manage the bucket (CRUD) and publish a link.

***/helpers/label_detector :*** Helpers to manage the label requests (asking for a request and getting result)
