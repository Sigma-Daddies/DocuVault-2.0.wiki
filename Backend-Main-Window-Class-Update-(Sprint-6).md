# Backend Main Window Class Update Sprint 6
## Task Summary

**Task Name**: Backend - UserService Refactoring [#138]

**Task Assignee**: Rayver Punzalan

**Iteration**: Sixth Iteration

**Approved By**: Jan Paul Andre Victoria

**Date Started**: December 6, 2024

**Date Ended**: December 7, 2024

**Brief Description**: 
- Implemented logic to check if the user is logged in, and based on their role (admin or regular), the corresponding page is displayed after login.
- Added initialization of the LoginPage as the default startup page.
- On successful login, the user is redirected to either the Admin Dashboard or User Dashboard depending on their role.
- Integrated the MainWindow.xaml with MainWindow.xaml.cs for the navigation flow, ensuring smooth transitions between pages.