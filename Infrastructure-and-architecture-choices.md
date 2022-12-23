

## UML

The following UML has been given after some reflection at the start of the project.
Keep in mind that at this point we are only at a part 02 of the project (Work in progress)
So not all functionalities have been implemented yet. For example in part 03 we will deploy on AWS and the Main will have its own public API for a client to use


![amt-uml-diagram](https://user-images.githubusercontent.com/45587342/209365444-a0dcec50-8fb8-471f-b342-7a673b011588.png)


## Sequence Diagram

The following Sequence Diagram has been given after some reflection at the start of the project.

![amt-sequence-diagram](https://user-images.githubusercontent.com/45587342/209365170-6c0ea305-f0f2-4d0f-867c-a2030c84830a.png)


## Project File architecture

### Label Detector Microservice ([LINK](https://github.com/Lange-Vecerina/AMT_TEAM04-Project_LabelDetector))

![image](https://user-images.githubusercontent.com/45587342/209367213-7390c278-3196-4555-9782-c44bce4d4a10.png)

***/controller :*** Contains the controller layer of our microservice.

***/dto :*** Contains the DTO of ou microservice.

***/service :*** Contains our microservice implementation.

***/service/exceptions :*** Contains custom exceptions used in implementation.


### Data Object Microservice ([LINK](https://github.com/Lange-Vecerina/AMT_TEAM04-Project_DataObject))

![image](https://user-images.githubusercontent.com/45587342/209366172-64409580-7c83-41e6-8e46-35ea38b61f86.png)

***/controller :*** Contains the controller layer of our microservice.

***/dto :*** Contains the DTO of ou microservice.

***/service :*** Contains our microservice implementation.

***/service/exceptions :*** Contains custom exceptions used in implementation.


### Main ([LINK](https://github.com/Lange-Vecerina/AMT_TEAM04-Project_API))

![image](https://user-images.githubusercontent.com/45587342/209367385-169ddc16-b0ce-4b4b-86e5-2cee4c6a91cf.png)

***/scenarios :*** Contains 3 different testing scenarios


