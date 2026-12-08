# COBOL Student Account Management System - Documentation

## Overview

This documentation covers the COBOL-based Student Account Management System, which provides core functionality for managing student financial accounts. The system is composed of three main COBOL programs that work together to deliver account balance inquiries, credit operations, and debit operations.

---

## COBOL Programs

### 1. MainProgram (`main.cob`)

**Purpose:**
The main entry point of the Account Management System. This program presents an interactive menu-driven interface that allows users to perform various account operations.

**Key Functions:**
- Display a user-friendly menu with four options
- Accept user input and validate choices (1-4)
- Route user requests to the appropriate operation
- Control program flow with a continuation loop until exit is selected
- Terminate the program gracefully

**Key Variables:**
- `USER-CHOICE` (PIC 9): Stores the user's menu selection
- `CONTINUE-FLAG` (PIC X(3)): Controls the main program loop

**Menu Options:**
1. **View Balance** - Displays the current account balance
2. **Credit Account** - Adds funds to the student account
3. **Debit Account** - Withdraws funds from the student account
4. **Exit** - Terminates the program

**Business Rules:**
- The program operates in a loop until the user explicitly selects "Exit"
- Invalid menu choices display an error message and re-prompt the user
- All operations route through the Operations program

---

### 2. Operations (`operations.cob`)

**Purpose:**
The operations handler program that processes all account transactions. It acts as a business logic layer, handling credit operations, debit operations, and balance inquiries while enforcing business rules.

**Key Functions:**
- **TOTAL Operation**: Retrieves and displays the current account balance
- **CREDIT Operation**: Adds a specified amount to the account balance
  - Accepts user input for the credit amount
  - Updates the persistent balance in DataProgram
  - Displays the new balance
- **DEBIT Operation**: Withdraws a specified amount from the account balance
  - Accepts user input for the debit amount
  - Validates sufficient funds before processing
  - Updates the persistent balance only if funds are available
  - Displays the new balance or error message

**Key Variables:**
- `OPERATION-TYPE` (PIC X(6)): The type of operation to perform
- `AMOUNT` (PIC 9(6)V99): The transaction amount (up to 9999.99)
- `FINAL-BALANCE` (PIC 9(6)V99): The working balance value

**Business Rules:**
- **Insufficient Funds Check**: A debit operation will fail if the account balance is less than the requested debit amount. No partial debits are allowed.
- **Data Persistence**: All balance updates must be written back to the DataProgram persistent storage
- **Balance Format**: All amounts use a fixed-point decimal format (6 digits with 2 decimal places, max value 9999.99)
- **Transaction Flow**: Every operation requires communication with DataProgram to maintain data consistency
- **Positive Amounts Only**: The system assumes all input amounts are positive values

---

### 3. DataProgram (`data.cob`)

**Purpose:**
The data management program responsible for persistent storage and retrieval of account balance information. This program serves as the single source of truth for all account data.

**Key Functions:**
- **READ Operation**: Retrieves the current stored balance and passes it to the calling program
- **WRITE Operation**: Accepts a new balance value and updates the persistent storage

**Key Variables:**
- `STORAGE-BALANCE` (PIC 9(6)V99): The persistent account balance (initialized to 1000.00)
- `OPERATION-TYPE` (PIC X(6)): Specifies READ or WRITE operation
- `PASSED-OPERATION` (PIC X(6)): Linkage section variable for receiving operation type
- `BALANCE` (PIC 9(6)V99): Linkage section variable for data exchange

**Initial State:**
- Default student account balance: **1000.00** (currency units)

**Business Rules:**
- The balance is maintained in STORAGE-BALANCE throughout the program's execution
- Data exchange occurs exclusively through the LINKAGE SECTION
- READ operations do not modify the balance
- WRITE operations replace the entire balance with the new value
- No transaction logging or audit trails are implemented in this version

---

## System Architecture

```
MainProgram (Entry Point)
    │
    ├─ User Input/Menu Display
    └─ Call Operations with operation type
         │
         └─ Operations (Business Logic)
              │
              ├─ Retrieve Balance (Call DataProgram READ)
              ├─ Process Transaction (CREDIT/DEBIT logic)
              ├─ Update Balance (Call DataProgram WRITE)
              └─ Display Result
                   │
                   └─ DataProgram (Data Storage)
                        │
                        ├─ Store/Retrieve STORAGE-BALANCE
                        └─ Return to Operations
```

---

## Data Flow Examples

### Example 1: View Balance
1. User selects option 1 from MainProgram menu
2. MainProgram calls Operations with operation type 'TOTAL '
3. Operations calls DataProgram with 'READ' operation
4. DataProgram returns current STORAGE-BALANCE
5. Operations displays the balance to the user
6. Control returns to MainProgram menu

### Example 2: Credit Account
1. User selects option 2 from MainProgram menu
2. MainProgram calls Operations with operation type 'CREDIT'
3. Operations prompts user for credit amount
4. Operations calls DataProgram 'READ' to get current balance
5. Operations adds the credit amount to the balance
6. Operations calls DataProgram 'WRITE' with the new balance
7. Operations displays the new balance
8. Control returns to MainProgram menu

### Example 3: Debit Account (Successful)
1. User selects option 3 from MainProgram menu
2. MainProgram calls Operations with operation type 'DEBIT '
3. Operations prompts user for debit amount
4. Operations calls DataProgram 'READ' to get current balance
5. Operations checks if balance >= debit amount (validation)
6. If sufficient: Operations subtracts amount and calls DataProgram 'WRITE'
7. Operations displays the new balance
8. Control returns to MainProgram menu

### Example 4: Debit Account (Insufficient Funds)
1. User selects option 3 from MainProgram menu
2. MainProgram calls Operations with operation type 'DEBIT '
3. Operations prompts user for debit amount
4. Operations calls DataProgram 'READ' to get current balance
5. Operations checks if balance >= debit amount
6. If insufficient: Operations displays error message and does NOT modify balance
7. Control returns to MainProgram menu

---

## Technical Notes

### COBOL Conventions Used
- **IDENTIFICATION DIVISION**: Defines program names and structure
- **DATA DIVISION**: Contains WORKING-STORAGE (local variables) and LINKAGE SECTION (inter-program communication)
- **PROCEDURE DIVISION**: Contains the executable logic
- **CALL Statement**: Used for inter-program communication with parameter passing
- **EVALUATE Statement**: COBOL's equivalent to switch/case statements for menu routing

### Data Types
- `PIC 9`: Single numeric digit
- `PIC 9(6)V99`: 6-digit integer with 2 decimal places (fixed-point decimal)
- `PIC X(3)` / `PIC X(6)`: Character strings of fixed length

### Program Termination
- MainProgram uses `STOP RUN` for graceful termination
- Operations and DataProgram use `GOBACK` to return control to their callers

---

## Student Account Business Rules Summary

1. **Initial Balance**: New student accounts start with a balance of 1000.00
2. **Balance Range**: Valid balance range is 0.00 to 9999.99
3. **Debit Restriction**: Students cannot withdraw more than their current balance (no overdrafts)
4. **Credit Unlimited**: There is no upper limit on credits within the system's numeric range
5. **Decimal Precision**: All amounts maintain exactly 2 decimal places
6. **No Negative Transactions**: The system does not support negative amounts
7. **Atomic Operations**: Each transaction (credit or debit) is atomic—partial transactions do not occur

---

## Maintenance Notes

- The system currently stores balance in memory only. For production use, consider integrating with a database system
- No audit logging is currently implemented; consider adding transaction history tracking
- Input validation is minimal; consider adding checks for negative amounts and format validation
- Error handling is basic; consider implementing more detailed error codes and recovery procedures

---

## System Sequence Diagrams

### Complete Operation Flow - Credit/Debit with Validation

```mermaid
sequenceDiagram
    participant User
    participant MainProgram
    participant Operations
    participant DataProgram
    participant Display

    User->>MainProgram: User Input (Choice 1-4)
    MainProgram->>Operations: CALL Operations (Operation Type)
    
    alt Operation = TOTAL (View Balance)
        Operations->>DataProgram: CALL 'READ' Operation
        DataProgram->>DataProgram: Retrieve STORAGE-BALANCE
        DataProgram-->>Operations: Return Current Balance
        Operations->>Display: Display "Current balance: X.XX"
    
    else Operation = CREDIT
        Operations->>Display: Prompt "Enter credit amount: "
        Display->>User: Show Prompt
        User->>Operations: Enter Amount
        Operations->>DataProgram: CALL 'READ' Operation
        DataProgram-->>Operations: Return Current Balance
        Operations->>Operations: ADD Amount to Balance
        Operations->>DataProgram: CALL 'WRITE' (New Balance)
        DataProgram->>DataProgram: Update STORAGE-BALANCE
        DataProgram-->>Operations: Confirm Write
        Operations->>Display: Display "New balance: X.XX"
    
    else Operation = DEBIT
        Operations->>Display: Prompt "Enter debit amount: "
        Display->>User: Show Prompt
        User->>Operations: Enter Amount
        Operations->>DataProgram: CALL 'READ' Operation
        DataProgram-->>Operations: Return Current Balance
        
        alt Balance >= Amount (Sufficient Funds)
            Operations->>Operations: SUBTRACT Amount from Balance
            Operations->>DataProgram: CALL 'WRITE' (New Balance)
            DataProgram->>DataProgram: Update STORAGE-BALANCE
            DataProgram-->>Operations: Confirm Write
            Operations->>Display: Display "New balance: X.XX"
        
        else Balance < Amount (Insufficient Funds)
            Operations->>Display: Display "Insufficient funds error"
            Note over DataProgram: Balance NOT Updated
        end
    end
    
    Operations-->>MainProgram: GOBACK (Return Control)
    MainProgram->>MainProgram: Return to Menu Loop
    MainProgram->>User: Display Menu Again
```

### View Balance Operation (Detailed)

```mermaid
sequenceDiagram
    participant User
    participant MainProgram as MainProgram<br/>(Menu)
    participant Operations as Operations<br/>(Business Logic)
    participant DataProgram as DataProgram<br/>(Storage)

    User->>MainProgram: Select Option 1
    MainProgram->>MainProgram: USER-CHOICE = 1
    MainProgram->>Operations: CALL Operations<br/>USING 'TOTAL '
    
    Operations->>Operations: OPERATION-TYPE = 'TOTAL '
    Operations->>DataProgram: CALL DataProgram<br/>USING 'READ', FINAL-BALANCE
    
    DataProgram->>DataProgram: IF OPERATION-TYPE = 'READ'<br/>MOVE STORAGE-BALANCE<br/>to BALANCE parameter
    DataProgram-->>Operations: Return with Balance Value
    
    Operations->>Operations: Display "Current balance: " + FINAL-BALANCE
    Operations-->>MainProgram: GOBACK
    MainProgram->>User: Show Menu Again
```

### Credit Account Operation (Detailed)

```mermaid
sequenceDiagram
    participant User
    participant MainProgram as MainProgram<br/>(Menu)
    participant Operations as Operations<br/>(Business Logic)
    participant DataProgram as DataProgram<br/>(Storage)

    User->>MainProgram: Select Option 2
    MainProgram->>Operations: CALL Operations<br/>USING 'CREDIT'
    
    Operations->>Operations: OPERATION-TYPE = 'CREDIT'
    Operations->>User: Display "Enter credit amount: "
    User->>Operations: Input AMOUNT (e.g., 500.00)
    
    Operations->>DataProgram: CALL DataProgram<br/>USING 'READ', FINAL-BALANCE
    DataProgram-->>Operations: Return Current STORAGE-BALANCE
    
    Operations->>Operations: ADD AMOUNT<br/>TO FINAL-BALANCE<br/>(1000.00 + 500.00 = 1500.00)
    
    Operations->>DataProgram: CALL DataProgram<br/>USING 'WRITE', FINAL-BALANCE
    DataProgram->>DataProgram: MOVE FINAL-BALANCE<br/>TO STORAGE-BALANCE<br/>(1500.00)
    DataProgram-->>Operations: Operation Complete
    
    Operations->>Operations: Display "Amount credited.<br/>New balance: 1500.00"
    Operations-->>MainProgram: GOBACK
    MainProgram->>User: Show Menu Again
```

### Debit Account Operation - Success Case (Detailed)

```mermaid
sequenceDiagram
    participant User
    participant MainProgram as MainProgram<br/>(Menu)
    participant Operations as Operations<br/>(Business Logic)
    participant DataProgram as DataProgram<br/>(Storage)

    User->>MainProgram: Select Option 3
    MainProgram->>Operations: CALL Operations<br/>USING 'DEBIT '
    
    Operations->>Operations: OPERATION-TYPE = 'DEBIT '
    Operations->>User: Display "Enter debit amount: "
    User->>Operations: Input AMOUNT (e.g., 300.00)
    
    Operations->>DataProgram: CALL DataProgram<br/>USING 'READ', FINAL-BALANCE
    DataProgram-->>Operations: Return Current STORAGE-BALANCE (1000.00)
    
    Operations->>Operations: IF FINAL-BALANCE >= AMOUNT?<br/>(1000.00 >= 300.00: TRUE)
    
    Operations->>Operations: SUBTRACT AMOUNT<br/>FROM FINAL-BALANCE<br/>(1000.00 - 300.00 = 700.00)
    
    Operations->>DataProgram: CALL DataProgram<br/>USING 'WRITE', FINAL-BALANCE
    DataProgram->>DataProgram: MOVE FINAL-BALANCE<br/>TO STORAGE-BALANCE<br/>(700.00)
    DataProgram-->>Operations: Operation Complete
    
    Operations->>Operations: Display "Amount debited.<br/>New balance: 700.00"
    Operations-->>MainProgram: GOBACK
    MainProgram->>User: Show Menu Again
```

### Debit Account Operation - Failure Case (Detailed)

```mermaid
sequenceDiagram
    participant User
    participant MainProgram as MainProgram<br/>(Menu)
    participant Operations as Operations<br/>(Business Logic)
    participant DataProgram as DataProgram<br/>(Storage)

    User->>MainProgram: Select Option 3
    MainProgram->>Operations: CALL Operations<br/>USING 'DEBIT '
    
    Operations->>Operations: OPERATION-TYPE = 'DEBIT '
    Operations->>User: Display "Enter debit amount: "
    User->>Operations: Input AMOUNT (e.g., 1500.00)
    
    Operations->>DataProgram: CALL DataProgram<br/>USING 'READ', FINAL-BALANCE
    DataProgram-->>Operations: Return Current STORAGE-BALANCE (1000.00)
    
    Operations->>Operations: IF FINAL-BALANCE >= AMOUNT?<br/>(1000.00 >= 1500.00: FALSE)
    
    Operations->>Operations: Display "Insufficient funds<br/>for this debit."
    
    Note over DataProgram: STORAGE-BALANCE<br/>Remains 1000.00<br/>(NO WRITE OPERATION)
    
    Operations-->>MainProgram: GOBACK
    MainProgram->>User: Show Menu Again
```

