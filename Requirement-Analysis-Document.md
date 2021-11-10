# Requirement Analysis Document

## This document serves as a contractual basis between the customer and the developer. Contains functional and non-function requirements.

### 1. Introduction

This section contains a brief overview of the function of the system and the reasons for its development, its scope, and references to the development context.

### 1.1 Purpose of the system

The purpose of this app is to help doctors see the medical history of their patients without having to search for patients paper records. This means the doctors save more time and focus on the task at hand -- treating an ill person and saving lives. When the patient arrives for a consultation, the doctor can just quickly lookup said patient's profile containing their medical history and write up the appropriate treatment. 

### 1.2 Scope of the system

This is a mobile application developed to view and manage patient data which comprises of, and not limited to, patient name, disease history, medication administered, date of arrival, consultation and treatment cost. Once this data is saved onto the system it will be stored for the doctor's perusal. This is another alternative to the traditional physical file system or the digital system that can only be accessed at stationary points (i.e reception/help desk)

### 1.3 References

The following are links to the current environment of patient systems in South Africa:

Electronic health information systems for public health care in South Africa: a review of current operational systems https://www.researchgate.net/publication/320859337_Electronic_health_information_systems_for_public_health_care_in_South_Africa_a_review_of_current_operational_systems
The hospital goes digital to stop the spread of Covid-19 from patients to healthcare workers https://www.iol.co.za/the-star/news/hospital-goes-digital-to-stop-spread-of-covid-19-from-patients-to-health-care-workers-50145544
Health Information Solutions https://healthsystems.co.za/health-information-solutions/

### 2. Current system

Before the Coronavirus pandemic last year, a majority of [public] medical facilities kept paper records of patients' medical records. This grew into an inefficient system where retrieving a patient's medical file became tedious.  

## 3. Proposed system

### 3.1 Overview

The proposed new system is a platform for doctors can communicate with patients. Medical practitioners are able to see their patients based on a booking system then assist patient's medical conditions. The information can be stored in a BED file. After collecting the file in a generous way we then want to generate a Power PI interface to display the data

### 3.2 Functional requirements

1. Login and registration for doctor and patient
2. Display the patient's medical history if they have used the app before
3. Storing date and time of consultation between doctor and patient (i.e. which doctor has seen which patient)
4. When a doctor logs in, list the patients they are associated with
5. A booking system for the patients with a booking option. Selecting a doctor by category
6. Doctors can select available booking slots
7. Patients are able to view their past appointments
8. Doctors are able to view and manage their upcoming and past appointments.

### 3.3 Nonfunctional requirements

A nice UI design
Easy to use layout
A reliable website
Implementation through a computer or a mobile device
Power PI interface to display the data collected from a patient

# Software Architecture

## Client-Server Architecture Model

The client-server model is a distributed application structure that partitions tasks or workloads between the providers of a resource or service, called servers, and service requesters called clients. Often clients and servers communicate over a computer network on separate hardware, but both client and server may reside in the same system. A server host runs one or more server programs, which share their resources with clients. A client usually does not share any of its resources, but it requests content or service from a server. Clients, therefore, initiate communication sessions with servers, which await incoming requests.

The "client-server" characteristic describes the relationship of cooperating programs in an application. The server component provides a function or service to one or many clients, which initiate requests for such services. Servers are classified by the services they provide. For example, a web server serves web pages and a file server serves computer files. A shared resource may be any of the server computer's software and electronic components, from programs and data to processors and storage devices. The sharing of resources of a server constitutes a service.

Whether a computer is a client, a server, or both, is determined by the nature of the application that requires the service functions. For example, a single computer can run a web server and file server software at the same time to serve different data to clients making different kinds of requests. The client software can also communicate with server software within the same computer. Communication between servers, such as synchronizing data, is sometimes called inter-server or server-to-server communication.

In the client-server model, the server is often designed to operate as a centralized system that serves many clients. The computing power, memory, and storage requirements of a server must be scaled appropriately to the expected workload. Load-balancing and failover systems are often employed to scale the server beyond a single physical machine. 

The following are typical features of a client/server application:

1. A client program can request services from multiple server programs
2. A client program does not need to be aware of the actual subprograms that provide a service
3. Multiple subprograms can work together to provide the service
4. Multiple client programs can request services from a single server program
5. A server program can provide multiple services
6. Typically, the server program runs on a machine that is remote from the machine running the client program

#### Diagram of Client-Server Architecture

![](https://digitalthinkerhelp.com/ezoimgfmt/i.ibb.co/QkvfjDh/cna.png?ezimgfmt=rs:600x360/rscb1/ng:webp/ngcb1)

## Types of Client-Server Architecture

### **1-Tier Architecture**

- In the 1-tier architecture, all client/server configuration settings, user interface environments, data logic, and marketing logic system exist on the same system. These types of services are reliable but it is very difficult tasks to handle because they contain all data in different variance, which are allotted the replication of the entire work. This architecture also contains different layers. 

 ![](https://digitalthinkerhelp.com/ezoimgfmt/i.ibb.co/kG4qWqR/1teir.png?ezimgfmt=rs:500x344/rscb1/ng:webp/ngcb1)

 For example – Presentation, Business, Data Access layer with using of a single software package. All data is saved on the local machine. Some applications, which manage all three tiers like as an MP3 player, MS Office; but these types of applications are presented under 1-tier architecture applications. 

### **2-Tier Architecture**
- 2-tier architecture provides the best client/server environment that helps to store user interface on the client system and all database is saved on the server machine. Business logic and database logic exist on the client otherwise server, but they are required to be maintained. When data logic and business are gathered on the client terminal then it is known as “fat client thin server architecture”. But if Business Logic and Data Logic are controlled at the server machine then it is known as “thin client fat server architecture”.

 ![](https://digitalthinkerhelp.com/ezoimgfmt/i.ibb.co/hMXD29s/2-tier.png?ezimgfmt=rs:592x355/rscb1/ng:webp/ngcb1)

  In this architecture, client and server machines are connected directly incorporation because if the client is firing any input for server terminal then in between should not any intermediate. So, it delivers the output at the fastest rate and ignores misunderstandings between the other clients. For example – an online ticket reservations program, in which 2-tier architecture is used.

 ##### Benefits are:
  
   
  - Easy to design all applications
  - Maximum user satisfaction
  - Implementation of Homogeneous Environment
  - Best performance
 
##### Limitations are:

  - Poor performance due to growing number of connections of each user
  - Less security
  - All clients are totally dependent upon the manufacturer’s database.
  - Less portability means this architecture is totally dependent upon the particular database.
  
### **3-Tier Architecture**
- In this 3-tier architecture, middleware is needed because if the client machine sends the request to the server machine then firstly this request is received by the middle layer, and finally this request is obtained to the server. So, firstly response of the server is received by the middle layer then it is obtained to the client machine. All data logic and business logic are stored on the middleware. Due to the use of middleware,  to improve its flexibility and deliver excellent performance.

 ![](https://digitalthinkerhelp.com/ezoimgfmt/i.ibb.co/1L1kKjh/3teir.png?ezimgfmt=rs:720x341/rscb1/ng:webp/ngcb1)

- 3-tier architecture is divided into 3 layers such as presentation layer (Client Tier), the Application layer (Business Tier) and the Database layer (Data Tier). The client machine handles the presentation layer, the Application layer controls the Application layer, and finally, Server machine takes care of the Database layer.

##### Benefits are:

 - Best performed data integrity
 - Improved security to 2-tier architecture
 - Hide database structure

##### Limitation is:

- To increase the complexity of communication in between client and server because in which middleware is also used

### **N-Tier Architecture**
- This architecture is also known as the “Multitier Architecture”, so it is a scaled form of 3-tier architecture. In this architecture, entire presentations, application processing, and data management functions are isolated from each other.

##### Benefit is:
 - It delivers the flexible and reusable applications.
##### Limitation is:
 - Harder to implement because it uses the complex structure (componentization of tiers)