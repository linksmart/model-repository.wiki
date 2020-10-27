
## **1. Overview**

The goal of this service is to provide a common framework for easy creation and management of Domain and Deployment Models for LS.

Almost everyone project has to deal with some domain specific information/knowledge and with some deployment specific information (IP addresses, event topics and so on). Application specific deployment information is needed to configure LS for each particular application. Usually such deployment information is tightly connected with the domain model, as they both are related to the same objects from the physical world (e.g., buildings, rooms, appliances, sensors, actuators …). To avoid developing the same ideas several times or to hardcode deployment-specific properties of the entities it would be feasible to have a common framework for domain and deployment models, so that they all use the same concepts and data formats to describe different entities across components.

Domain and Deployment Models are going to be considered as:

-   **Domain Model**  - describing objects of the physical world relevant to the application, e.g., buildings, rooms, appliances, sensors and actuators.

-   **Deployment Model**  - describing deployment-specific properties of the entities in Domain Model, similar to the data available in the  [Resource Catalog](https://docs.linksmart.eu/display/MR/Domain+and+Deployment+Models#), e.g., IP Address, MQTT broker/topic.

The goal is to have a common procedure to describe entities of the software systems getting build with and around LinkSmart, to have common understanding, and to increase code re-use. In the optimal case, there would be components dealing with generic application logic that can be dynamically configured and re-used across applications. For example, the  **Deployment Model**  can be used as a basis for unifying the configuration of  [Device Connectors](https://docs.linksmart.eu/pages/viewpage.action?pageId=2130036)  or other device integration components, which in turn will enable creating tools/GUI allowing to configure different Device Connectors, and etc.

## **2. Realization**

Assuming that a  **UML**  is used to specify the  **Domain Model**, encompassing at least a  _Class Diagram_  and an  _Object Diagram_, then the  **Deployment Model**  is implemented by customization/extension of these  _Class_  and  _Object Diagrams_. The Metadata Interchange (XMI) format will be used as standard data format to store and exchange the resulting UML models. XMI representation of the  **Deployment Model**  is used afterwards to automatically create a  [JSON version](https://docs.linksmart.eu/display/MR/Serialization+Format+Specification)  which can be directly used by LinkSmart components and applications. The following diagram summarizes the overall process:

![](https://docs.linksmart.eu/download/attachments/5570602/LinkSmart-Models-workflow.png?version=1&modificationDate=1502814195000&api=v2)

The following Class Diagram represents deployment information required by LinkSmart.

  

![](https://docs.linksmart.eu/download/attachments/5570602/LinkSmart22.jpg?version=1&modificationDate=1502814692000&api=v2)

  

This Information should be available in the final Deployment Model. Considering a particular Domain Model as a starting point, to develop a Deployment Model from it the following actions are needed:

1.  Identify Domain Model classes which are kind-of LinkSmart classes (Device, Resource, …)
2.  Use Stereotypes to mark these classes in the Domain Model (in the UML Class Diagram)
3.  Extend the Domain Classes definition with attributes from the corresponding LS classes
4.  Identify associations in the Domain Model corresponding to associations in the LS Model
5.  Use stereotypes to mark/tag these associations.  
      
    

The following Class and Association Stereotypes should be defined beforehand in the UML model:

1.  **<<Device Stereotype>>**  - a class stereotype indicating correlation with LinkSmart Device class
2.  **<<Resource Stereotype>>**  - a class stereotype indicating correlation with LinkSmart Resource class
3.  **<<LS_association>>**  - an association stereotype indicating correlation with LinkSmart association (From: class Device, To: class Resource)  
      
    

For Example, starting from a simple Domain Model with the following Class Diagram:

  

![](https://docs.linksmart.eu/download/attachments/5570602/Simple_domain_Class-Diagram.png?version=1&modificationDate=1502814768000&api=v2)

  

and with the following Object Diagram:

![](https://docs.linksmart.eu/download/attachments/5570602/Simple_domain_Object-Diagram.png?version=1&modificationDate=1502814803000&api=v2)

  

[simple_domain.vpp](https://docs.linksmart.eu/download/attachments/5570602/simple_domain.vpp?version=1&modificationDate=1502886908000&api=v2)[, simple_domain.xmi](https://docs.linksmart.eu/download/attachments/5570602/simple_domain.xmi?version=1&modificationDate=1502886983000&api=v2)

we have to identify the Domain Model classes which are kind-of LinkSmart classes and apply to them the appropriate stereotypes. Assuming that the Class_1 is a kind of LinkSmart Device and that the Class_2 is a kind of LinkSmart Resource and the association with the name Assoc is a kind of LinkSmart association, then the Domain Model Class Diagram is modified in the following form after the application of the stereotypes to it.

  

![](https://docs.linksmart.eu/download/attachments/5570602/Simple_domain_Class-Diagram_w_stereot.png?version=1&modificationDate=1502884968000&api=v2)

  

The Object Diagram is not much different from the original one after applying the Link Smart Stereotypes.

  

![](https://docs.linksmart.eu/download/attachments/5570602/Simple_domain_Object-Diagram_w_stereot.png?version=1&modificationDate=1502885028000&api=v2)

  

  

[simple_domain_w_stereot.vpp,](https://docs.linksmart.eu/download/attachments/5570602/simple_domain_w_stereot.vpp?version=1&modificationDate=1502887067000&api=v2)  [simple_domain_w_stereot.xmi](https://docs.linksmart.eu/download/attachments/5570602/simple_domain_w_stereot.xmi?version=1&modificationDate=1502887103000&api=v2)

  

The current implementation is using a simplified version of the LinkSmart UML model, where the protocol information is specified as an attribute of the Resource class. The expected value is a string in JSON format as defined in the [Serialization Format Specification](https://docs.linksmart.eu/display/MR/Serialization+Format+Specification).

  

![](https://docs.linksmart.eu/download/attachments/5570602/LinkSmart_reduced.png?version=1&modificationDate=1502885154000&api=v2)

  

[LinkSmart22_reduced.vpp,](https://docs.linksmart.eu/download/attachments/5570602/LinkSmart22_reduced.vpp?version=1&modificationDate=1502887217000&api=v2)  [LinkSmart22_reduced.xmi](https://docs.linksmart.eu/download/attachments/5570602/LinkSmart22_reduced.xmi?version=1&modificationDate=1502887239000&api=v2)

  

The nest step is to extend the Class Definition of the identified classes with specification of additional attributes, covering the information in the respective LinkSmart classes. The names of these attributes are getting "ls_" as a prefix to easy distinguish them from the domain specific attributes in the implementation.

  

![](https://docs.linksmart.eu/download/attachments/5570602/Simple_deploy_Class-Diagram.png?version=1&modificationDate=1502885684000&api=v2)

  

In the Domain Model Object Diagram we need to define appropriate values for all of the new attributes.

  

![](https://docs.linksmart.eu/download/attachments/5570602/Simple_deploy_Object-Diagram.png?version=1&modificationDate=1502885930000&api=v2)

  

The resulting Deployment Model [simple_deployment.vpp](https://docs.linksmart.eu/download/attachments/5570602/simple_deployment.vpp?version=1&modificationDate=1502887392000&api=v2)  can be exporter in XMI format [simple_deployment.xmi](https://docs.linksmart.eu/download/attachments/5570602/simple_deployment.xmi?version=1&modificationDate=1502887446000&api=v2)  and using the repository functionality we can create deployment model in  [JSON format](https://docs.linksmart.eu/download/attachments/5570602/simple_deployment.json?version=1&modificationDate=1502887826000&api=v2).

## **3. Repository Functionality**

The  [Model Repository API](https://docs.linksmart.eu/display/MR/Model+Repository+API)  section describes how the service can be used and what functions it provides.