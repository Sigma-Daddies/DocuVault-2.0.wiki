# Sprint 3 Backend Progress Report
## Task Summary

**Task Names**: DocuVault 2.0 folder file structure modifications [#67], Back End - Access Database connection modification [#69]

**Task Assignee**: Karl Nathan Rosales

**Iteration**: Third iteration Iteration

**Date Started**: November 16, 2024

**Date Ended**: November 21, 2024

**Access Database Connection Modification**: 
- Made the connection a reusable class to the access (MS Access) database it's own class in the 'Data' folder instead making separate connections in 2 classes in the Register page and Login page.

**File/Code Structure Modification:**

- Made a 'Services' folder to contain the functions of each page/section
- Made a 'Data' folder to contain the classes for the database connections
- Transferred 'IsAthenticated' function to UserService.cs
- Transferred 'GetUserFromDatabase' function to UserService.cs
- Separated the function to register a new user from the Btn_Register_Click
- Made a new function to register a new user and put it in the UserService.cs

### **However, to implement the new suggested structure that was discussed with a meeting with Mentor Alamo, some of this changes was deemed invalid to make way for future developments.**