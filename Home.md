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

Create a software that helps organize the animal shelter so they can help more animals find homes.

# **Use Cases**

* UC1: Add a new animal to the shelter
  * FR1: A user shall log-in (if not already logged in)
  * FR2: The user shall select an option to add a new animal
  * FR3: The user shall enter the new animal's information
  * FR4: A new animal's information shall include: type of animal, name of animal, personality, medical history, age, adoption status, date added to shelter
  * FR5: The system shall store the animal's information in a persistent way
  * FR6: The user shall log out (if use of the system is completed)
* UC2: Log pet vaccination details 
  * FR1: A user shall log-in (if not already logged in)
  * FR7: The user shall select an option to view an animal
  * FR8: The user shall select an option to edit the animal's vaccination details
  * FR9: The system shall store the animal's updated vaccination details in a persistent way
  * FR6: The user shall log out (if use of the system is completed)
* UC3: Provide medical history and behavioral information of animals
  * FR1: A user shall log-in (if not already logged in)
  * FR7: The user shall select an option to view an animal
  * FR10: The system shall display the animal's information: its type, name, personality, medical history, age, any upcoming vet appointments, adoption status, date added to shelter
  * FR6: The user shall log out (if use of the system is completed)
* UC4: Provide lists of animals who are and are not ready for adoption
  * FR1: A user shall log-in (if not already logged in)
  * FR11: The user shall select an option to view animals either ready or not ready for adoption
  * FR12: The system shall display a list of the animals by the selected adoption status
  * FR6: The user shall log out (if use of the system is completed)
* UC5: Schedule veterinary appointments for animals
  * FR1: A user shall log-in (if not already logged in)
  * FR13: The user shall select an option to make an appointment
  * FR14: The user shall select an option of what type of appointment: vaccination or checkup
  * FR15: The user shall enter the appointment information: date and time, location, vet name, animal
  * FR16: The system shall store the appointment information in a persistent way
  * FR6: The user shall log out (if use of the system is completed)
* UC6: Track veterinary appointments for animals
  * FR1: A user shall log-in (if not already logged in)
  * FR17: The user shall select an option to view upcoming appointments
  * FR18: The system shall display a list of upcoming appointment dates and the animals they are for
  * FR6: The user shall log out (if use of the system is completed)
* UC7: Update an animal once they have been adopted
  * FR1: A user shall log-in (if not already logged in)
  * FR7: The user shall select an option to view an animal
  * FR19: The user shall select an option to edit the animal's adoption status
  * FR20: The user shall set the animal's status to adopted
  * FR21: The user shall add contact information of the animal's new family
  * FR22: The contact information shall include: name, phone number, email, address
  * FR23: The system shall store the animal's updated adoption status and new family's contact information in a persistent way
  * FR6: The user shall log out (if use of the system is completed)

# **Constraints**

The project must use dotnet version 8 and produce a console project as the user interface.