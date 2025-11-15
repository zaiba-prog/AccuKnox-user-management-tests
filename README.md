# AccuKnox – OrangeHRM User Management Automation Tests

This repository contains automation scripts for the **User Management Module** of the OrangeHRM demo site, as part of the **AccuKnox QA Trainee Practical Assessment**.

The automation is written using **Playwright (JavaScript)** and simulates the following user management actions:
- Login
- Navigate to Admin → User Management → Users
- Add User (Simulation, since demo site does not save)
- Search User
- Edit User (Simulation)
- Delete User (Simulation)

> ⚠️ **Important:**  
> The OrangeHRM demo site does *NOT* save newly added users.  
> Therefore, full E2E functionality cannot be performed.  
> Simulation logs are used instead of live actions.

---

## 📁 Project Structure

`tests/` – Contains all Playwright test specs  
`playwright.config.js` – Playwright configuration file  
`package.json` – Project dependencies & scripts  
`README.md` – Project documentation  

