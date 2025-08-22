Library App
Description
The Library App is a modular .NET application designed to manage library operations such as patron management, book loans, and membership renewals. It follows a clean architecture pattern with distinct layers for application core logic, infrastructure, and a console-based user interface.

Project Structure
Key Classes and Interfaces
Library.ApplicationCore
Entities:
Patron: Represents a library patron.
Loan: Represents a book loan.
Interfaces:
IPatronRepository: Defines methods for patron data access.
ILoanRepository: Defines methods for loan data access.
ILoanService: Provides business logic for managing loans.
IPatronService: Provides business logic for managing patrons.
Library.Infrastructure
Data:
JsonData: Handles loading and saving data from JSON files.
JsonPatronRepository: Implements IPatronRepository for JSON-based data storage.
JsonLoanRepository: Implements ILoanRepository for JSON-based data storage.
Library.Console
ConsoleApp: The main entry point for the console application, managing user interactions and state transitions.
ConsoleState: Enum representing the different states of the console application.
CommonActions: Enum defining common user actions.
Usage
Build the Project:

Run the Console Application:

Unit Tests: Run the unit tests to ensure the application logic is functioning as expected:

License
This project is licensed under the MIT License.