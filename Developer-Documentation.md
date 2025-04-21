# Setup
* Make sure your environment has .NET SDK Version 8 installed
* Make sure your environment has Git installed
* Run the following command to clone the repository:
  *  `git clone https://github.com/jlongbsu/CS690-AnimalShelterProject`

# Testing the Application
* Change directory into the solution folder with the following command:
  * `cd AnimalShelterProject`
* Run the following command to see if the tests are passing:
  * `dotnet test`

# Running the Application
* Change directory into the solution folder with the following command:
  * `cd AnimalShelterProject`
* Change directory into the project:
  * `cd AnimalShelter`
* Run the project
  * `dotnet run`

# Development
The repository is protected so that you can not directly commit to main. The following steps are how you can contribute to the project:
  * Create a branch
  * Write your changes to the codebase
  * Run the tests as shown above, ensuring they pass
  * Commit/push your branch
  * Create a pull request

# Making a Release
* Change directory into the solution folder with the following command:
  * `cd AnimalShelterProject`
* Run `dotnet publish`
* Feel free to create `accounts.txt`, `adopted.txt`, `animals.txt`, `appointments.txt`, and `vaccines.txt` and fill them with some data (optional)
* Create a zip file of the executables by running the following command:
  * `zip -r AnimalShelterProject.zip *`
* Create a release in GitHub with a new version number and notes. Include the zip file