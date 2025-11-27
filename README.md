# 🔐 Assembly String Encryption System

A comprehensive x86 Assembly language project featuring password authentication and multiple string encryption methods. Built for DOS environment using MASM/TASM.

## 📋 Table of Contents
- [Features](#features)
- [Team Members & Contributions](#team-members--contributions)
- [System Requirements](#system-requirements)
- [Installation & Usage](#installation--usage)
- [Encryption Methods](#encryption-methods)
- [Password System](#password-system)
- [Screenshots](#screenshots)

## ✨ Features

### 1. **Secure Password System**
- Password creation with strength validation
- Real-time strength checking (uppercase, lowercase, digits, special characters)
- 3-attempt limit for password setup
- Password verification before accessing main features

### 2. **Multiple Encryption Methods**
- **Uppercase Conversion**: Converts all characters to uppercase
- **Lowercase Conversion**: Converts all characters to lowercase
- **String Reversal**: Reverses the entire input string
- **Special Character Encryption**: Replaces characters with special symbols using time-based randomization
- **All-in-One Encryption**: Combines XOR encryption with dynamic key generation

### 3. **Interactive Menu System**
- User-friendly command-line interface
- Input validation at every step
- Clear error messages and prompts

### 4. **String Input Validation**
- Length validation (1-9 characters)
- Character validation (alphabets only)
- Real-time error handling

### 5. **Decryption Feature**
- Optional decryption display
- Preserves original string for verification
- User-controlled output

### 6. **Robust Error Handling**
- Invalid length detection
- Invalid character detection
- Invalid menu option handling
- Password mismatch tracking

## 👥 Team Members & Contributions

### Member 1: Naimur Rahman
**Responsibilities:**
- ✅ Password Set functionality
- ✅ Password strength validation system
- ✅ Comprehensive error handling throughout the program
- ✅ Reverse string encryption implementation

**Key Procedures:**
- `SetPassword` - Handles password creation and validation
- `CheckStrength` - Validates password complexity
- `ENC_REVERSE` - Implements string reversal encryption

---

### Member 2: Aparup
**Responsibilities:**
- ✅ Input taking mechanism and validation
- ✅ Main menu encryption entry command
- ✅ Special character encryption using time-based randomization
- ✅ All-in-one encryption with XOR operations
- ✅ Exit message and program termination

**Key Procedures:**
- `TAKING_INPUT` - Handles user input with validation
- `ENC_SPECIAL` - Special character encryption logic
- `ENC_ALL` - Combined encryption method
- `EXIT_PROGRAM` - Graceful program termination

---

### Member 3: Promee
**Responsibilities:**
- ✅ Uppercase encryption handling
- ✅ Lowercase encryption handling
- ✅ Decryption functionality
- ✅ Output display and formatting

**Key Procedures:**
- `ENC_UPPERCASE` - Converts string to uppercase
- `ENC_LOWERCASE` - Converts string to lowercase
- `DECRYPT_STRING` - Displays original string
- `PRINTING` - Output formatting and display

## 🖥️ System Requirements

- **Assembler**: MASM 5.0+ or TASM
- **Environment**: DOS or DOSBox
- **Memory**: 640KB RAM
- **Model**: Small memory model

## 🚀 Installation & Usage

### Assembly and Linking
```bash
# Using MASM
MASM filename.asm;
LINK filename.obj;

# Using TASM
TASM filename.asm
TLINK filename.obj
```

### Running the Program
```bash
filename.exe
```

### Program Flow
1. **Set Password**: Create a strong password with:
   - At least one uppercase letter
   - At least one lowercase letter
   - At least one digit
   - At least one special character

2. **Enter Password**: Verify your password (3 attempts allowed)

3. **Choose to Encrypt**: Press `1` to continue or any other key to exit

4. **Enter String Length**: Input a number between 1-9

5. **Enter String**: Type your alphabetic string

6. **Select Encryption Method**: Choose from 5 available options

7. **View Encrypted Output**: See your encrypted string

8. **Optional Decryption**: Press `Y` to view the original string

## 🔒 Encryption Methods

### 1. Uppercase Encryption
Converts all characters to uppercase using bitwise AND operation.
```
Input:  Hello
Output: HELLO
```

### 2. Lowercase Encryption
Converts all characters to lowercase using bitwise OR operation.
```
Input:  Hello
Output: hello
```

### 3. Reverse String
Reverses the character order of the input string.
```
Input:  Hello
Output: olleH
```

### 4. Special Character Encryption
Replaces characters with special symbols using time-based randomization.
```
Input:  Hello
Output: #@!$% (varies each time)
```

### 5. All Characters Encryption
Advanced XOR-based encryption with dynamic key generation.
```
Input:  Hello
Output: Complex encrypted output
```

## 🔐 Password System

### Password Strength Requirements
- ✅ Minimum one uppercase letter (A-Z)
- ✅ Minimum one lowercase letter (a-z)
- ✅ Minimum one digit (0-9)
- ✅ Minimum one special character
- ✅ Maximum 20 characters

### Security Features
- 3 attempts to set a strong password
- 3 attempts to enter correct password
- Access denied after failed attempts
- No password visibility during input

## 📸 Screenshots

*(Add your program screenshots here)*

## 🛠️ Technical Details

- **Language**: x86 Assembly (16-bit)
- **Memory Model**: Small
- **Stack Size**: 256 bytes (100H)
- **Maximum String Length**: 20 characters
- **DOS Interrupts Used**: INT 21H (DOS services)

## ⚠️ Error Messages

- `Wrong key pressed. Press number between 0-9`: Invalid length input
- `Wrong key pressed. Please select from the existing options`: Invalid menu selection
- `Wrong string pressed! Give the correct string`: Non-alphabetic characters detected
- `Weak password! Try again`: Password doesn't meet strength requirements
- `Incorrect password! Tries left: X`: Password mismatch
- `Access denied! Too many failed attempts`: Exceeded password attempts

## 📝 License

This project is created for educational purposes as part of an Assembly Language course.

## 🤝 Contributing

This is an academic project. Feel free to fork and modify for learning purposes.

## 📧 Contact

For questions or suggestions, please contact the team members through the course portal.

---

**Note**: This program is designed for DOS environment. For modern systems, use DOSBox or similar emulators.

*Developed with ❤️ using x86 Assembly Language*