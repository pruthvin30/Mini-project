# ATM Kiosk Transaction Simulator (Python)

## Project Description

This project simulates a **basic ATM kiosk transaction system** using Python.
It allows a user to enter card details, verify the PIN, withdraw an amount, and store the transaction data.

The program also simulates capturing a picture using **NumPy** and stores the transaction information using **Pandas** in a CSV file.

This project is mainly designed for **learning purposes** to demonstrate the use of:

* Python input/output
* NumPy arrays
* Pandas DataFrame
* File storage using CSV

---

## Features

* Card number input
* PIN verification
* Cash withdrawal
* Simulated picture capture using NumPy
* Transaction storage using Pandas
* CSV file transaction record

---

## Technologies Used

* Python
* NumPy
* Pandas

---

## Project Structure

```
ATM-Kiosk-Project
│
├── atm_kiosk.py          # Main Python program
├── ATM_transaction.csv   # Stored transaction records
└── README.md             # Project documentation
```

---

## Program Workflow

1. Display welcome message for ATM kiosk.
2. User enters **card number**.
3. User enters **PIN**.
4. System verifies the PIN.
5. If the PIN is correct:

   * User enters withdrawal amount.
   * A sample picture is generated using NumPy.
6. Transaction details are stored in a **Pandas DataFrame**.
7. Data is saved to **ATM_transaction.csv**.
8. Transaction success message is displayed.

---

## Algorithm

1. Start the program.
2. Display ATM welcome message.
3. Input card number and PIN.
4. Check whether the entered PIN matches the stored PIN.
5. If the PIN is incorrect, cancel the transaction.
6. If the PIN is correct:

   * Enter withdrawal amount.
   * Generate a random NumPy array to simulate picture data.
7. Store card number, amount, and picture data in a Pandas DataFrame.
8. Append the transaction to a CSV file.
9. Display transaction success message.
10. End the program.

---

## Example Output

```
Welcome to ATM Kiosk

Enter the card number: 12345678
Enter PIN: 1476
Enter the Amount to Withdraw: 2000

Stored Picture Data (Pixel Values):
[[123  45 200  34  87]
 [ 56  98  11 234  67]
 [ 90  21  44  77  12]
 [ 88 190  76  33  59]
 [ 10  65  99  41  72]]

Transaction Successful
Amount Withdrawn: 2000
```

---

## How to Run the Program

1. Install required libraries:

```
pip install numpy pandas
```

2. Run the program:

```
python atm_kiosk.py
```

---

## Future Improvements

* Add camera integration for real image capture
* Add multiple transactions
* Add balance checkin
