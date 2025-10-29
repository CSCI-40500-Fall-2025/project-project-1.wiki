### 1. **Input validation for Login page**
**File:** [front-end/src/Pages/LoginPane](https://github.com/CSCI-40500-Fall-2025/project-project-1/blob/main/front-end/src/Pages/LoginPage/LoginPane.tsx)

**Function `validateInputs()`:**

Checks that user input fields are valid before sending a login request to the backend.

- Ensures the email field is not empty and matches a valid email pattern using regex.
- Ensures the password field is not empty and meets minimum length/security requirements.

---

### 2. **Input validation for Register Page**
**File:** [front-end/src/Pages/RegisterPane](https://github.com/CSCI-40500-Fall-2025/project-project-1/blob/main/front-end/src/Pages/LoginPage/RegisterPane.tsx)

**Function `validateInputs()`:**

Checks that register input fields are valid before sending a create new user request to the backend.
- Ensures username is at a valid length.
- Ensures the email field is not empty and matches a valid email pattern using regex.
- Ensures the password field is not empty and meets minimum length/security requirements.
- Ensures the confirmPassword field is equal to password.