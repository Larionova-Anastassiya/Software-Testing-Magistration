# Demo Blaze Test Automation

My name is Larionova Anastassiya, and this is my Robot Framework project where I automated some test cases for the website [Demo Blaze](https://www.demoblaze.com/).  
I made this project as part of my Software Test Automation homework to practice creating reliable automated tests.

---

## Project Structure

Project/
├── resources/
│ ├── resources.robot # Custom keywords for actions like Sign Up, Login, Logout, Buy Product and Variables like URL, username, password, browser
└── testCases/
└ ├── test.robot # Test cases using the keywords

## Test Cases

1. **Sign Up Test** – registers a new user  
2. **Login Test** – logs in with the user  
3. **Logout Test** – logs out from the account  
4. **Login Again Test** – logs in again after logout  
5. **Buy Product Test** – adds a product to the cart and verifies it

All tests use **keywords** from `keywords.robot` and variables from `variables.robot`.

---

## Requirements

- Python 3.x  (use Python 3.13.8)
- [Robot Framework](https://robotframework.org/)  
- [SeleniumLibrary](https://robotframework.org/SeleniumLibrary/SeleniumLibrary.html)  
- Chrome browser + matching ChromeDriver  

---

## How to Run

1. Open terminal/command prompt  
2. Navigate to the `testCases` folder:

```bash
cd path/to/Project/testCases

Run all tests with:
robot test.robot
