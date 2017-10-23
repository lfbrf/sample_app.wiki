# 10.1.2   
## 1) Confirm by submitting various invalid combinations of username, email, and password that the edit form won’t accept invalid submissions.  
### A: Ok i try invalid email, password and username and now a messages in red apear.  
# 10.1.3     
## 1) Add a line in Listing 10.9 to test for the correct number of error messages. Hint: Use an assert_select (Table 5.2) that tests for a div with class alert containing the text “The form contains 4 errors.”  
### A: assert_select "div.nav"