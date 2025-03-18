Welcome to the CS690-AnimalShelterProject wiki!

# **Scenario: A Day in the Life of Clara**

**Morning**

Clara walks through the local animal shelter she manages. She greets the cats and dogs, checking on their food and water. In one of the kennels, she notices a new dog named Max. “Did someone already log his vaccination details?” she wonders, flipping through a pile of papers on her desk.

 

**Late Morning**

A family arrives at the shelter, interested in adopting a kitten. Clara introduces them to Luna, one of the shelter’s oldest cats. They ask questions about Luna’s medical history and personality, but Clara struggles to find all the information in the scattered files.

 

**Lunch**

During lunch, Clara talks to her assistant, Tom, about their upcoming adoption event. “We need to know which pets are ready for adoption and who still needs vaccines or checkups,” she says. Tom nods but looks overwhelmed. “We need a better way to track all this,” he replies.

 

**Afternoon**

Clara spends the afternoon on the phone, coordinating with a vet about vaccination schedules. She realizes she’s double-booked some of the pets and missed an appointment for another. “If we had a system to track appointments and health records, this wouldn’t happen,” she mutters.

 

**Evening**

Back home, Clara reflects on the shelter’s challenges. “We’re doing good work, but we need to be more organized to help more animals find homes,” she thinks.

# **Business Requirement**

Create a software that will provide an organized way of tracking animal shelter information, including medical history, vet appointments, and adoption status, so more animals find homes.

# **Use Cases**

* ## UC1: Add a new animal to the shelter
  * ### Functional Requirements
    * [FR1: A user shall log-in (if not already logged in)](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/1)
    * [FR2: The user shall select an option to add a new animal](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/2)
    * [FR3: The user shall enter the new animal's information](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/3)
    * [FR4: A new animal's information shall include: type of animal, name of animal, personality, medical history, age, adoption status, date added to shelter](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/4)
    * [FR5: The system shall store the animal's information in a persistent way](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/5)
    * [FR6: The user shall log out (if use of the system is completed)](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/6)
  * ### Nonfunctional Requirements
    * [NFR1: The system shall only allow access to authorized users by means of a log-in prompt at system start up](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/24)
    * [NFR2: The system shall confirm a successful addition to the user within 2 seconds](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/25)


* ## UC2: Log pet vaccination details
  * ### Functional Requirements 
    * [FR1: A user shall log-in (if not already logged in)](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/1)
    * [FR7: The user shall select an option to view an animal](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/7)
    * [FR8: The user shall select an option to edit the animal's vaccination details](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/8)
    * [FR9: The system shall store the animal's updated vaccination details in a persistent way](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/9)
    * [FR6: The user shall log out (if use of the system is completed)](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/6)
  * ### Nonfunctional Requirements
    * [NFR1: The system shall only allow access to authorized users by means of a log-in prompt at system start up](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/24)
    * [NFR3: The system shall confirm a successful update to the user within 2 seconds](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/27)


* ## UC3: Provide medical history and behavioral information of animals
  * ### Functional Requirements
    * [FR1: A user shall log-in (if not already logged in)](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/1)
    * [FR7: The user shall select an option to view an animal](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/7)
    * [FR10: The system shall display the animal's information: its type, name, personality, medical history, age, any upcoming vet appointments, adoption status, date added to shelter](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/10)
    * [FR6: The user shall log out (if use of the system is completed)](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/6)
  * ### Nonfunctional Requirements
    * [NFR1: The system shall only allow access to authorized users by means of a log-in prompt at system start up](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/24)
    * [NFR4: The system shall display search results within 2 seconds](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/26)


* ## UC4: Provide lists of animals who are and are not ready for adoption
  * ### Functional Requirements
    * [FR1: A user shall log-in (if not already logged in)](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/1)
    * [FR11: The user shall select an option to view animals either ready or not ready for adoption](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/11)
    * [FR12: The system shall display a list of the animals by the selected adoption status](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/12)
    * [FR6: The user shall log out (if use of the system is completed)](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/6)
  * ### Nonfunctional Requirements
    * [NFR1: The system shall only allow access to authorized users by means of a log-in prompt at system start up](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/24)
    * [NFR5: The system shall display search results within 2 seconds](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/28)


* ## UC5: Schedule veterinary appointments for animals
  * ### Functional Requirements
    * [FR1: A user shall log-in (if not already logged in)](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/1)
    * [FR13: The user shall select an option to make an appointment](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/13)
    * [FR14: The user shall select an option of what type of appointment: vaccination or checkup](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/14)
    * [FR15: The user shall enter the appointment information: date and time, location, vet name, animal](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/15)
    * [FR16: The system shall store the appointment information in a persistent way](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/16)
    * [FR6: The user shall log out (if use of the system is completed)](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/6)
  * ### Nonfunctional Requirements
    * [NFR1: The system shall only allow access to authorized users by means of a log-in prompt at system start up](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/24)
    * [NFR6: The system shall confirm a successful appointment addition to the user within 2 seconds](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/29)


* ## UC6: Track veterinary appointments for animals
  * ### Functional Requirements
    * [FR1: A user shall log-in (if not already logged in)](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/1)
    * [FR17: The user shall select an option to view upcoming appointments](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/17)
    * [FR18: The system shall display a list of upcoming appointment dates and the animals they are for](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/18)
    * [FR6: The user shall log out (if use of the system is completed)](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/6)
  * ### Nonfunctional Requirements
    * [NFR1: The system shall only allow access to authorized users by means of a log-in prompt at system start up](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/24)
    * [NFR7: The system shall display search results within 2 seconds](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/30)



* ## UC7: Update an animal once they have been adopted
  * ### Functional Requirements
    * [FR1: A user shall log-in (if not already logged in)](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/1)
    * [FR7: The user shall select an option to view an animal](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/7)
    * [FR19: The user shall select an option to edit the animal's adoption status](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/19)
    * [FR20: The user shall set the animal's status to adopted](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/20)
    * [FR21: The user shall add contact information of the animal's new family](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/21)
    * [FR22: The contact information shall include: name, phone number, email, address](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/22)
    * [FR23: The system shall store the animal's updated adoption status and new family's contact information in a persistent way](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/23)
    * [FR6: The user shall log out (if use of the system is completed)](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/6)
  * ### Nonfunctional Requirements
    * [NFR1: The system shall only allow access to authorized users by means of a log-in prompt at system start up](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/24)
    * [NFR8: The system shall confirm a successful update to the user within 2 seconds](https://github.com/jlongbsu/CS690-AnimalShelterProject/issues/31)

# **Constraints**

The project must use dotnet version 8 and produce a console project as the user interface.