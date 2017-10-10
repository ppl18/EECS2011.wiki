# Introduction

This assignment is meant to replicate a banking system, which includes a chequing account, credit account and demand loan account, with associated conditions and limitations for each class. This banking system is implemented by having an abstract class for the main "Banking" class, this is then inherited by each of the three banking classes. There is also an accountLog class that is associated with each banking subclass, which tracks the static information about each account upon creation and thereon keeps tracks of all activity operated on said account. Within the main banking class, there is an arrayList to store references to each instantiations of any of the 3 banking accounts. When a bank account is instantiated, an accompanying AccountLog class is created for it in the bank account's constructor, both of these objects have their references stored in their respective ArrayLists delcared in the banking class. Upon instantiation of an AccountLog an another ArrayList is created in the AccountLog class to store all the strings that are to contain information about all transactions that occur its accompanying bank account. The use of ArrayLists in instrumental in implementing a banking system due to the volatile nature of account creation and deletion, this necessitates a data structure that allows us to keep dynamically store and object references. The structure of our banking system is shown in the following representation:

(Abstract Class) Banking class
	-ChequingAccount implements Account
		-instantiates an Accountlog class
	-CreditAccount implements Account
		-instantiates an Accountlog class	
	-DemandLoan implements Account
		-instantiates an Accountlog class
	-AccountLog
		-ArrayList for all method calls (Stores Strings)
	-ArrayList for for all accounts
	-ArrayList for all accountlogs

## Banking Account

## Chequing Account

### Class Invariant:

(1) Each customer has a unique Social Security Number that is provided by the customer
when an account is created for the customer.
(2) Whenever a customer makes a request to cancel an account, the account is always
treated as actually cancelled at the end of the calendar month. Whenever the bank
terminates an account, the account is always cancelled immediately.
(3) Each customer cannot possess more than one checking account and cannot possess
more than one credit account at any point in time.
(4) Interest on negative balances for both checking accounts and credit accounts are
calculated using the method described in the document
/cs/course/2011E/CIBC_Overdraft_Protection_Service_Addendum.pdf
(5) The Credit Exceed Limit (CLE) penalty is $29. 

One of three overdraft protections must be chosen for this class:
- A1(a) Option 1. No Overdraft Protection: with this option, if a withdrawal from the
  checking account would cause the balance to be less than 0, then the withdrawal will
  be declined, and a Non-Sufficient Funds (NSF) penalty will be charged.

- A1(b) Option 2. Pay Per Use Overdraft Protection.

- A1(c) Option 3. Monthly Fixed Fee Overdraft Protection. 

### Methods

void setOverdraftOption(boolean newNoOverdraftProtection, boolean newPayPerUseFeeOverdraft,
			boolean newMonthlyFeeOverdraft)

- Precondition:
- Postcondition:

B1. withdrawAmount()
 Withdraw a specified amount from a specified account.

B2. depositAmount()
 Deposit a specified amount into a specified account.

B3. createAccount()
 Create an account of a specified type.

B4. cancelAccount()
 Cancel a specified account.

B5. suspendAccount()
 Suspend a specified account.

B6. reactivateAccount()
 Reactivate a specified account.

B7. getbalance() 
 Return the current balance of a specified account.

B8. terminateAccount()
 Terminate a specified account and convert the Indebtedness to a demand loan.

B9. setOverdraftOption():
 Set the overdraft protection option of a specified checking account to one of the three
 overdraft protection options.

B10. setLimit()
 Set the Overdraft Limit Amount of a specified checking account to a specified
 amount; or set the Credit Limit of a specified credit account to a specified amount.

B11. transferAmount()
 Transfer a specified amount from one specified account to another specified
 account



Loop Invariant:

## Credit Loan Account

### Class Invariant:

B1. withdrawAmount()
 Withdraw a specified amount from a specified account.

B2. depositAmount()
 Deposit a specified amount into a specified account.

B3. createAccount()
 Create an account of a specified type.

B4. cancelAccount()
 Cancel a specified account.

B5. suspendAccount()
 Suspend a specified account.

B6. reactivateAccount()
 Reactivate a specified account.

B7. getbalance() 
 Return the current balance of a specified account.

B8. terminateAccount()
 Terminate a specified account and convert the Indebtedness to a demand loan.

B9. setOverdraftOption():
 Set the overdraft protection option of a specified checking account to one of the three
 overdraft protection options.

B10. setLimit()
 Set the Overdraft Limit Amount of a specified checking account to a specified
 amount; or set the Credit Limit of a specified credit account to a specified amount.

B11. transferAmount()
 Transfer a specified amount from one specified account to another specified
 account

## Demand Loan Account

## AccountLog

### Class Invariant:

C1. sortAccountLog():
- use the Insertion Sort algorithm to sort all the records in the accountLog by
 Customer Security Number (SIN), such that any record with a smaller SIN will be
ordered before any record with a larger SIN, and for records with the same
Customer Security Number any record with an earlier Date and Time will be
ordered before any record with a later Date and Time.

C2. processAccountLogEndOfDay():
- process records in the accountLog at the end of each business day according to the
rules in the document
/cs/course/2011E/CIBC_Overdraft_Protection_Service_Addendum.pdf
and Rule 1 and Rule 2 for credit accounts above.

C3. processAccountLogEndOfMonth():
- process records in the accountLog at the end of each calendar month according to
the rules in the document
/cs/course/2011E/CIBC_Overdraft_Protection_Service_Addendum.pdf
and Rule 1 and Rule 2 for credit accounts above.

C4. saveAccountLog(): 
 - save the accountLog to a file.

C5. retrieveAccountLog()
 - retrieve the previously saved accountLog from a file. 