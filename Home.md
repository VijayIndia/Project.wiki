The Main Operations are split into smaller particles for better understanding


**1)Storage Flow:**

Receiving Request->Logging Request->Business Logic->Logging business logic->Storing Data in Database->Retry Mechanism->Storing Data in Database


**2)Retrieval Flow:**

Receiving Request->Logging Request->Business Logic->Logging business Logic->Retrieving Data from Database->Retry Mechanism->Sending Response to Requestor

**Receiving Request:**

	i)SOAP Request	
	ii)Rest API Request
		->Spring REST API
		->Jersey REST API or RESTEasy API
        iii)Difference between Spring REST API and RESTEasy API

 **Logging Request:**

	i)Writing Framework to Log the latency, Method Called, Request & Response, Number of attempts

  **Business Logic:**

	i)Need to follow MVC Architecture
	ii)Need to Learn Efficient OOPS concepts & Design Pattern
	iii)Reusable Code-Making Common functions like Date, Printing Json and common methods in common util

   **Storing Data in Database:**

	i)Storing in Sql using Hibernate
	ii)Storing in Sql using Sql queries(Native Sql Queries)
	iii)Storing in Sql using StoredProcedures
	iv)Storing in Sql using HibernateTemplate or JdbcTemplate
	v)Storing in NoSql using (Unknown)
	
                     
