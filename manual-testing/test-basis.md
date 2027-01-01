# Test basis read on 2026-12-30 with GET requests only (nothing typed or submitted)

## https://www.automationexercise.com/login, signup form (session token removed)
```html
<div class="signup-form"><!--sign up form-->
<h2>New User Signup!</h2>
<form action="/signup" method="POST">
<input type="hidden" name="csrfmiddlewaretoken">
<input type="text" data-qa="signup-name" placeholder="Name" name="name" value="" required/>
<input type="email" data-qa="signup-email" placeholder="Email Address" name="email" value="" required/>
<input type="hidden" name="form_type" value="signup">

<button type="submit" data-qa="signup-button" class="btn btn-default">Signup</button>
</form>
</div><!--/sign up form-->
```

## https://www.automationexercise.com/signup
HTTP 200. Same content as /login except the session token, so the account and address page is not reachable by opening it.

## https://www.automationexercise.com/test_cases
```text
Test Case 1: Register User
1. Launch browser
2. Navigate to url 
'http://automationexercise.com'
3. Verify that home page is visible successfully
4. Click on 'Signup / Login' button
5. Verify 'New User Signup!' is visible
6. Enter name and email address
7. Click 'Signup' button
8. Verify that 'ENTER ACCOUNT INFORMATION' is visible
9. Fill details: Title, Name, Email, Password, Date of birth
10. Select checkbox 'Sign up for our newsletter!'
11. Select checkbox 'Receive special offers from our partners!'
12. Fill details: First name, Last name, Company, Address, Address2, Country, State, City, Zipcode, Mobile Number
13. Click 'Create Account button'
14. Verify that 'ACCOUNT CREATED!' is visible
15. Click 'Continue' button
16. Verify that 'Logged in as username' is visible
17. Click 'Delete Account' button
18. Verify that 'ACCOUNT DELETED!' is visible and click 'Continue' button

Test Case 5: Register User with existing email
1. Launch browser
2. Navigate to url 
'http://automationexercise.com'
3. Verify that home page is visible successfully
4. Click on 'Signup / Login' button
5. Verify 'New User Signup!' is visible
6. Enter name and already registered email address
7. Click 'Signup' button
8. Verify error 'Email Address already exist!' is visible

Test Case 23: Verify address details in checkout page
1. Launch browser
2. Navigate to url 
'http://automationexercise.com'
3. Verify that home page is visible successfully
4. Click 'Signup / Login' button
5. Fill all details in Signup and create account
6. Verify 'ACCOUNT CREATED!' and click 'Continue' button
7. Verify ' Logged in as username' at top
8. Add products to cart
9. Click 'Cart' button
10. Verify that cart page is displayed
11. Click Proceed To Checkout
12. Verify that the delivery address is same address filled at the time registration of account
13. Verify that the billing address is same address filled at the time registration of account
14. Click 'Delete Account' button
15. Verify 'ACCOUNT DELETED!' and click 'Continue' button
```

## https://www.automationexercise.com/api_list
```text
API 11: POST To Create/Register User Account
API URL:
https://automationexercise.com/api/createAccount
Request Method:
 POST
Request Parameters:
 name, email, password, title (for example: Mr, Mrs, Miss), birth_date, birth_month, birth_year, firstname, lastname, company, address1, address2, country, zipcode, state, city, mobile_number
Response Code:
 201
Response Message:
 User created!
```
