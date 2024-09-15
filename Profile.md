### Product Overview

The purpose of this project is to develop a RESTful Expense Tracker API using ASP.NET Core (C#). The API will allow users to track their income, expenses, and generate financial insights. This project will include user authentication, domain logic for budgeting and features like monthly summaries, savings goals, and expense categorization.

***

### Functional Features

**Sprint 1:**

1. **User Management**

    1. **User Registration:**  
       Users should be able to register an account by providing basic information (name, email, password).  
       Passwords should be encrypted.
    
    2. **User Login:**  
       Users should authenticate using JWT tokens or any other user authentication mechanism (e.g., OAuth2, session-based authentication).  
       Upon successful login, the API should return a JWT token or initiate the appropriate authentication flow.
    
    3. **Password Reset:**  
       Users should be able to reset their password via email.
    
    4. **User Profiles:**  
       Users can view and update their profiles (e.g., email, password, name).

2. **Expense and Income Management**

    1. **CRUD Operations for Expenses:**  
       - **Create an expense:** Users can log expenses with details such as amount, date, description, and category.  
       - **Read expenses:** Retrieve all expenses for the user, with filtering options (by date, category, etc.).  
       - **Update expenses:** Users can modify expense details (amount, category, etc.).  
       - **Delete expenses:** Users can delete any logged expense.
    
    2. **CRUD Operations for Income:**  
       Similar to expenses, users should be able to log income with details like amount, date, source, etc.
    
    3. **Expense Categories:**  
       Expenses should be categorized (e.g., food, transport, rent).  
       Users can create custom categories or use predefined ones.
    
    4. **Monthly Budgeting & Alerts:**  
       Users should be able to set a monthly budget.  
       The system should alert the user if they are approaching or exceeding their budget (e.g., 80% of the budget is spent).

***

**Sprint 2:**

3. **Domain Logic Features**

    1. **Monthly Summary:**  
       At the end of each month, the API should calculate and provide a summary of the user’s financial activity (total expenses, total income, remaining budget, etc.).
    
    2. **Savings Goal:**  
       Users can set savings goals, and the system will calculate and track their progress.  
       Users will be notified when they achieve a milestone (e.g., 50% of their goal reached).
    
    3. **Recurring Expenses:**  
       Users can set up recurring expenses (e.g., rent, subscriptions) that automatically log on a monthly basis.
    
    4. **Expense Insights:**  
       Provide insights into spending patterns, e.g., highest spending category or most expensive month.
    
    5. **Currency Conversion (Optional):**  
       If the user adds expenses in a different currency, the system can convert it to the user's preferred currency.
***
### Nonfunctional Features

1. **Performance:**
    - The API should handle multiple users and requests efficiently.

2. **Security:**
    - Use JWT for secure user authentication (or the security method chosen when selecting the authentication method).
    - Protect sensitive data such as passwords and financial information.

3. **Data Persistence:**
    - Use Entity Framework Core for database management.
    - Store users, expenses, incomes, and categories in a relational database.

4. **Documentation:**
    - Use Swagger for auto-generated API documentation.