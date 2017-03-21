# **Welcome to the Entity Framework 6 Training wiki!**

### **About Entity Framework - What is?**
- A type of ORM framework.
- ORM: A tool for storing data from: domain objects to relational DB's in an automated way.
  - Parts:
  	- Domain class objects
  	- Relational database objects
  	- Mapping information (To map objects to ER DB objects like stored procedures, tables, etc)
  - What allows?
  	- Keeps the DB design separated the domain class design
  	- This makes the app maintainable and extendable
  	- Automates standard CRUD operations
- Relational data works as domain specific objects
- What ORM implementation provides as services (concepts):
	- Change tracking
	- Identity resolution
	- Lazy loading
	- Query translation
- There are 3 scenarios to implement Entity Framework:
	- Database first: 	Generate Data Access Classes for Existing Database
	- Model first:		Create Database from the domain class
	- Code First:		Create Database and classes from DB model design (based on a model designer from EF)

### **Entity Framework architecture:**
	- Entity Data Model:
		- Conceptual Model:	Contains model classes and their relationships. Independent from DB table design.
		- Storage Model:	DB design model (DB objects: tables, views, sp's, etc)
		- Mapping:		Information about how conceptual model is mapped to storage model
	- LINQ to Entities:
		- A query language used to write queries against the object model (instead in the stored procs for example). Returns entities defined in the conceptual model. 
	- Entity SQL:
		- Other query language, but more difficult than LINQ to Entities. 
	- Object Service:
		- Main entry point for accessing data from the DB and to return it back. Is responsible for materialization (the process of converting data returned from an entity data provider to an entity object structure).
	- Entity Client Data Provider:
		- Converts LINQ to Entities / Entity SQL queries into a sql query, which is understood by the underlying database. It communicates with the ADO.NET data provider for sending - retrieving data from the DB.
	- ADO.Net Data Provider:
		- This layer communicates with the database using standard ADO.NET
	
### **Entity Framework setup:**
	- Distributed in 2 places (Entity Framework 5):
		- NuGet packages	(EntityFramework.dll includes especific features)
		- .NET Framework 	(core API)
	- Just EntityFramework.dll via NuGet (Entity Framework 6)
	
### **Setting up a Database (Entity - Relationship Sample for this project):**
  - Project: Business Rules for several apps
  	- Entity-Relationship Diagram:
![alt tag](https://github.com/kgoytizolo/EF6_NET_Training/blob/master/Business_Rules_Entity_Relationship_Diagram.jpg?raw=true)
  	- Tables to consider:
		- Main table: TBL_BUSINESS_RULES
  	- Relationships to consider:
		- **One to Many:** 
		  - TBL_BUSINESS_RULES > TBL_BUSINESS_RULES_TYPES
		  - TBL_BUSINESS_RULES > TBL_BUSINESS_RULES_CATEGORIES
		  - TBL_BUSINESS_RULES > TBL_USERS (Creation user / Last Modification user)
		  - TBL_APPLICATION > TBL_USERS 
		- **Many to Many:**
		  - TBL_TECHNOLOGIES_PROGRAMMING_LANGUAGES > TBL_TECHNOLOGIES / TLB_PROGRAMMING_LANGUAGE
		  - TBL_BUSINESS_RULES_TAGS > TBL_BUSINESS_RULES / TLB_TAGS
		  - TBL_APPLICATION_TECHNOLOGIES > TBL_APPLICATION / TLB_TECHNOLOGIES
		  - TBL_BUSINESS_RULES_PER_APPLICATION > TBL_BUSINESS_RULES / TBL_APPLICATION

### **Creating an Entity Data Model:**
  - We started creating a Model that describes entities and the relationships between them. 
  - Steps:
  	- Create a new project which target is .NET Framework 4.5.
  	- Add a new Entity Data Model by right clicking on the project in the solution explorer -> Add -> click New Item and select ADO.NET Entity Data Model.
  	- For this sample, rename item as "Application" and click "add" button.
  	- The Entity Data Model Wizard will allow you to choose the following options:
                  - EF Designer from database (Database first approach).
                  - Empty EF Designer model (model first approach).
                  - Empty Code First model (Code-First approach).
                  - Code First from database (Code-First approach).
  	- Select the first option "EF Designer from database" and click "Next" to continue with the example.
