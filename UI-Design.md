* **Main Menu**
  * The application displays the following options:
    * Add new animal to shelter
    * View/edit animals
    * View/add appointments
    * Quit

* **Add new animal to shelter**
  * The user is prompted to enter the new animal's information (type of animal, name of animal, personality, medical history, age, adoption status, date added to shelter)
  * The user submits the new entry
  * The entry is saved
  * The application asks if the user wants to add another animal:
    * If yes, repeat the above steps
    * If no, return to main menu

* **View/edit animals**
  * View
    * The user is prompted to enter an optional search filter (an animal's name. Can be blank to display all animals.) and adoption status filter (all statuses, not ready for adoption, ready for adoption, adopted)
    * Based off the provided filter criteria, a list of animals is displayed to the user (animal name, type, date added to shelter)
    * The user can then select an animal from the list and the application will display the animal's full information (type, name, personality, medical history, age, any upcoming vet appointments, adoption status, date added to shelter)
    * The user can choose to return to the main menu
  * Edit
    * While viewing a specific animal, the user can choose to edit its information
    * The user submits the updated information
    * The entry is saved, overriding any previously saved information
    * The application returns the user to the animal's overview
    * The user can choose to return to the search page

* **View/add appointments**
  * The application displays a list of upcoming appointments (the animal, type of appointment, date, and vet)
  * The user can select an option to add a new appointment:
    * The user is prompted to enter the animal, type of appointment, date and vet
    * The user submits the new entry
    * The new entry is saved
    * The application asks if the user wants to enter another appointment:
      * If yes, repeat the above steps
      * If no, return to the view appointments page
  * The user can choose to return to the main menu

* **Quit**
  * The application ends
