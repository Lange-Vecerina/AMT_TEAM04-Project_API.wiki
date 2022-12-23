

## UML

The following UML has been given after some reflection at the start of the project.
Keep in mind that at this point we are only at a part 01 of the project (Work in progress)
So not all functionalities have been implemented yet.

![amt lab aws architecture](https://user-images.githubusercontent.com/45587342/200424190-23a2f596-2707-4644-95af-0727b3bc7d1b.png)



## Sequence Diagram

The following Sequence Diagram has been given after some reflection at the start of the project.

![amt lab aws sequence schema](https://user-images.githubusercontent.com/45587342/200424257-4ac79d1d-053f-4bf9-bc27-1393518529a9.png)


## Project File architecture

![image](https://user-images.githubusercontent.com/45587342/200819487-9a290e1f-2691-43d9-a54e-4a8795ae7314.png)


***/docs :*** Contains a generated javadoc

***/client :*** Contains everything of the AWS client (login with the credentials and so on...)

***/helpers :*** Contains Helper implementation for managing buckets, label detectors and so on...

***/helpers/data_object :*** Helpers to manage the bucket (CRUD) and publish a link.

***/helpers/label_detector :*** Helpers to manage the label requests (asking for a request and getting result)
