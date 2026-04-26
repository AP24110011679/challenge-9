Overview
This program demonstrates the difference between assignment copy, shallow copy, and deep copy in Python, and how they impact data integrity when modifications are made.
 Features
Generates sample user data with files and usage
Creates three types of copies:
Assignment copy
Shallow copy
Deep copy
Modifies copied data based on roll number logic
Checks for data leakage and integrity issues
Displays a final integrity report
 Key Concept
Assignment Copy (=) → Shares the same memory (changes affect original)
Shallow Copy (copy.copy) → Copies outer structure but shares inner objects
Deep Copy (copy.deepcopy) → Fully independent copy
 Logic
If roll number is even → add a file
If odd → remove a file
Increase usage by 100 for all users
📊 Output
Shows data before and after modification
Compares original vs deep copy
Reports:
Leakage Count (data corrupted)
Safe Count (data unchanged)
Overlap Count (common files)
 Conclusion
Assignment and shallow copy can cause data corruption
Deep copy ensures safe and independent data handling
 Definition
Data Corruption:
Unintended changes in original data due to shared references or improper copying.
