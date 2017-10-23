# 10.1.2   
## 1) Confirm by submitting various invalid combinations of username, email, and password that the edit form won’t accept invalid submissions.  
### A: Ok i try invalid email, password and username and now a messages in red apear.  
# 10.1.3     
## 1) Add a line in Listing 10.9 to test for the correct number of error messages. Hint: Use an assert_select (Table 5.2) that tests for a div with class alert containing the text “The form contains 4 errors.”  
### A: assert_select "div.nav"
# 10.1.4
## 1) Double-check that you can now make edits by making a few changes on the development version of the application.
### A: Yes, now i can edit the profile.
## 2) What happens when you change the email address to one without an associated Gravatar?
### A: The app accepts the email address.
# 10.1.5
## 1) As noted above, by default before filters apply to every action in a controller, which in our cases is an error (requiring, e.g., that users log in to hit the signup page, which is absurd). By commenting out the only: hash in Listing 10.15, confirm that the test suite catches this error.
### A: If comented out the line, as an vistor witout acces the system, can edit the user and the test catch the error  
 FAIL["test_should_redirect_edit_when_logged_in_as_wrong_user"  and  
 FAIL["test_should_redirect_update_when_logged_in_as_wrong_user"  
