**Contents**
1. Introduction……………………………………………….2
2. Logical View …………………….……………………….3
3. Development View ………….……………………………7
4. Process View ………….…………………………………8
5. Physical View……….…………………………………….11
6. Use Case View…………………………………………….12




**Introduction**
4+1 is a view model used for "describing the architecture of software-intensive systems, based on the use of multiple, concurrent views". The views are used to describe the system from the viewpoint of different stakeholders, such as end-users, developers, system engineers, and project managers. The four views of the model are logical, development, process and physical view. In addition, selected use cases or scenarios are used to illustrate the architecture serving as the 'plus one' view. Hence, the model contains 4+1 views.


![image](https://user-images.githubusercontent.com/59417200/196361451-de8aefd7-294b-4177-9bfb-3eab6ab7ab7b.png)



**Logical View**
The logical view is concerned with the functionality that the system provides to end-users. UML diagrams are used to represent the logical view, and include class diagrams, and state diagrams

**Class Diagram:**
 A class diagram in the Unified Modeling Language (UML) is a type of static structure diagram that describes the structure of a system by showing the system's classes, their attributes, operations (or methods), and the relationships among objects.

The class diagram is the main building block of object-oriented modeling. It is used for general conceptual modeling of the structure of the application, and for detailed modeling, translating the models into programming code. Class diagrams can also be used for data modeling. The classes in a class diagram represent both the main elements, interactions in the application, and the classes to be programmed.

![image](https://user-images.githubusercontent.com/59417200/196361612-5a506a86-e6c0-4182-be50-9019df4146e5.png)


**World Bank Project Data Class Diagram:**

![image](https://user-images.githubusercontent.com/59417200/196361649-250c31fa-1004-4fa5-b2d7-b30d3e5bbf07.png)

State DiaState Diagram:
A state diagram is used to represent the condition of the system or part of the system at finite instances of time. It’s a behavioral diagram and it represents the behavior using finite state transitions. State diagrams are also referred to as State machines and State-chart Diagrams


**ETL Flow State Diagram:**

![image](https://user-images.githubusercontent.com/59417200/196361874-e527a220-b830-4cab-969c-336f0bf34dd7.png)

**BI State Diagram:**
![image](https://user-images.githubusercontent.com/59417200/196361973-a49d9d3f-6b89-4ee8-b6e9-f7a1cdeb6210.png)



**Development View**
The development view illustrates a system from a programmer's perspective and is concerned with software management. This view is also known as the implementation view.

**Package Diagram:**
A package diagram in the Unified Modeling Language depicts the dependencies between the packages that make up a model


![image](https://user-images.githubusercontent.com/59417200/196362081-6b6cf0f6-44f4-4a6f-aed3-d8bf6532c2c0.png)

**Component Diagram:**
A component diagram depicts how components are wired together to form larger components or software systems. They are used to illustrate the structure of arbitrarily complex systems.

![image](https://user-images.githubusercontent.com/59417200/196362199-02163b86-b24e-43da-b524-80c08ebd175a.png)

**Process View**

The process view deals with the dynamic aspects of the system, explains the system processes and how they communicate, and focuses on the run time behavior of the system. The process view addresses concurrency, distribution, integrator, performance, and scalability, etc.

**Sequence Diagram:**

World Bank Indicator Data:

![image](https://user-images.githubusercontent.com/59417200/196362349-ec684d2b-906e-4a19-a192-f0ccb8c4285b.png)


**World Bank Project Data:**


![image](https://user-images.githubusercontent.com/59417200/196362400-087724b5-ef35-42c6-8f09-e6b5d34f2858.png)

**Data Analytics Sequence Diagram:**

![image](https://user-images.githubusercontent.com/59417200/196362458-02afef99-201c-463f-9781-a2c1ce9291f1.png)

**Communication Diagram:**

![image](https://user-images.githubusercontent.com/59417200/196362524-ac0f5b0e-e3d8-43af-a147-1b6f33c39f39.png)

**Activity Diagram:**

![image](https://user-images.githubusercontent.com/59417200/196362684-e65a7d3e-e31d-49f7-876f-2e9cc7569640.png)

**Physical View**

The physical view (aka the deployment view) depicts the system from a system engineer's point of view. It is concerned with the topology of software components on the physical layer as well as the physical connections between these components.

![image](https://user-images.githubusercontent.com/59417200/196362779-aac9b33d-5359-41b7-8dba-d9dc1f7c7a23.png)


**Use Case View**
The description of an architecture is illustrated using a small set of use cases, or scenarios, which become a fifth view. The scenarios describe sequences of interactions between objects and between processes. They are used to identify architectural elements and to illustrate and validate the architecture design. They also serve as a starting point for tests of an architecture prototype. This view is also known as the use case view.

![image](https://user-images.githubusercontent.com/59417200/196362817-b2967b64-cb91-4968-89a7-a8ffb5aac769.png)

