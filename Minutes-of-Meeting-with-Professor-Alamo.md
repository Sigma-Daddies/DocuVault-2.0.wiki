# RND - Minutes of Meeting with Professor Alamo (A.K.A GOAT Mentor)
## Date: November 19, 2024

**Meeting Agendas:**
- Address concerns regarding GitHub sprints.
- Address possible solutions pertaining to the current and future program issues.
- Learn alternatives to the current solutions.


### Suggested Structure by THE Mentor:

**interface IUserRepository,**
GetByEmail(string email);

**IUserRoleRepository**
GetRoles(User user);

**CRUD**
Get, Create, Update, Delete
+ User (string id, string email, string password)
+ User Role (string id, string role)

**class UserPhpRepository : IUserRepository** {
   public LoginResult GetByEmail(string email) {
 
            //insert code for PHP
   }
}
 
**class UserInMemoryRepository(List<User> userList) : IUserRepository** {
      public LoginResult GetByEmail(string email) {
 
    return userList.FirstOrDefault(x => x.Email == email);
      }
}
 
 
**class UserInMemoryRoleRepository: IUserRoleRepository**
 
 
**Service**
business logic
+ iuserService
  
getUserByEmail
getUserByRole
getUserById
getUserRoles
isUserInRole

+ iidentityService
  
login
register
forgetPassword

**class IdentityService : IIdentityService **{
    IUserRepository userRepository; (UserPhpRepository,UserInMemoryRepository)
    IUserRoleRepository userRoleRepository;
    public LoginResult Login(string email, string password) {
        var user = userRepository.GetByEmail(email);
        if(user == null) throw Exception();
        var roles = userRoleRepository.GetRoles(user);
        return new LoginResult (user, roles);
    }
    
register
forgetPassword
}
 
**class FakeIdentityService : IIdentityService** {
      public LoginResult Login(string email, string password) {
         return new LoginResult (new User(email, password), ["admin","guest"]);
    }
    
register
forgetPassword
}
 
**class LoginResult { string Username, string[] Roles }**
 
### **MainForm.cs**
 
**public static Helper** {
   public IIdentityService MyIdentityService;
   public IUserSErvice MyUserService;
}
 
Helper.IdentityService, 
Helper.UserService (singleton)
 
 
**public void LoginButtonClick(object sender, EventArgs event)** {
    Helper.IdentityService.Login(textbox1.Text, textbox2.Text);
}


### **Brief Description**: 
- The pseudocode outlines the architecture of a document management system with a modular design, emphasizing separation of concerns and reusability. It provides services for managing user authentication, roles, and general user operations.


### **Key Components**:

**Data Access Layer (Repositories):**
- IUserRepository: Interface for retrieving user data.
- IUserRoleRepository: Abstracts user role management.
**Business Logic Layer (Services):**
- IIdentityService: Handles user authentication and registration logic.
- IUserService: Manages user operations (fetch by ID, fetch roles, etc.).
**Entities**
- User: Represents a user with properties like id, email, and password.
- User Role: Represents roles ("admin", "guest").
- LoginResult: Encapsulates a user's login result, including username and roles.
**UI Integration:**
- Helper Class: Provides static instances of IIdentityService and IUserService.
- MainForm.cs: Implements a UI event, such as LoginButtonClick, to call IdentityService.Login.

### **Functionalities:**
- Authentication.
- Role Management.
- Mocking for Testing.
- Separation of Concerns.

### **Key Takeaways:**
- Scalable Design: The system is designed to easily swap out repositories (e.g., from in-memory to PHP or database-backed).
- Testability: Mock services allow independent testing of business logic.
- Extendability: New features (e.g., role-based access) can be added without disrupting existing code.
- Modular Architecture: Layers separate concerns, making the system maintainable.

## **SUMMARY**
- This structure ensures flexibility for further development and robust handling of user authentication and role management in the document management system.


