Banking Application-
 
1. SignUp
2. SignIn
3. Deposit
4. Withdraw
5. Find By Id
6. Update
 
8. Transfer-
	1. initiatefundtransfer
     fromAccount, toAccount, Amount
	 condition-
	 if(AccountBalance>=Amount then transfer){
		generate otp by using SecureRandom
		send otp by email
	 }
	 else throw InsufficientFundException

	2. validateotp/{fromAccountNumber}/{toAccountNumber}/{amount}/{otp}
		if(valid otp){
			transfer fund
		}else{
			throw InvalidOTPException
		}

9. Delete By Id
10. Sort By Name
11. Filter By Name
12. Bank Statement- 
     - Mini Statement
	 - Last One Month
	 - Last 3 Months
	 - Last 6 Month
	 - Custom Date# banking_backend
Banking Project
