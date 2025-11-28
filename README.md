# Java Login System

A simple Java console-based login system that uses a `HashMap` to store predefined usernames and passwords. The program prompts the user for a username and password, validates the input, and displays whether the login is successful or not. Ideal for beginners learning Java basics.

## Features
- Stores multiple users using HashMap  
- Prompts for username and password  
- Validates user credentials  
- Displays login success or failure messages  
- Beginner-friendly and easy to understand  

## How It Works
1. Usernames and passwords are stored in a `HashMap<String, String>`.
2. The program reads input using `Scanner`.
3. It checks:
   - If the username exists  
   - If the password matches  
4. Displays the appropriate output.

## Sample Output
Enter username: admin
Enter password: admin123
Login Successful! Welcome admin
