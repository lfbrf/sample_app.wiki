 # Section 1
## 1) Visit /about in your browser and use the debug information to determine the controller and action of the params hash.
 ### A:
 controller: static_pages  
 action: about
## 2) In the Rails console, pull the first user out of the database and assign it to the variable user. What is the output of puts user.attributes.to_yaml? Compare this to using the y method via y user.attributes. 
 ### A:  
>> User.count  
   (0.3ms)  SELECT COUNT(*) FROM "users"  
=> 0  
>> User.first  
  User Load (0.4ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]  
=> nil  

  # Section 2  
## 1) Using embedded Ruby, add the created_at and updated_at “magic column” attributes to the user show page from Listing 7.4.  
## 2) Using embedded Ruby, add Time.now to the user show page. What happens when you refresh the browser? 

 # Section 3
## 1) With the debugger in the show action as in Listing 7.6, hit /users/1. Use puts to display the value of the YAML form of the params hash. Hint: Refer to the relevant exercise in Section 7.1.1.1. How does it compare to the debug information shown by the debug method in the site template?  
## 2) Put the debugger in the User new action and hit /users/new. What is the value of @user?

 # Section 4  
## 1) Associate a Gravatar with your primary email address if you haven’t already. What is the MD5 hash associated with the image?  
## 2) Verify that the code in Listing 7.12 allows the gravatar_for helper defined in Section 7.1.4 to take an optional size parameter, allowing code like gravatar_for user, size: 50 in the view. (We’ll put this improved helper to use in Section 10.3.1.)
## 3) The options hash used in the previous exercise is still commonly used, but as of Ruby 2.0 we can use keyword arguments instead. Confirm that the code in Listing 7.13 can be used in place of Listing 7.12. What are the diffs between the two?  

 # Section 5
## 1) In Listing 7.15, replace :name with :nome. What error message do you get as a result?  
 ### A:  
   NoMethodError in Users#new 
   error in line 8   
   <%= f.text_field :nome %>    
## 2) Confirm by replacing all occurrences of f with foobar that the name of the block variable is irrelevant as far as the result is concerned. Why might foobar nevertheless be a bad choice? 

 # Section 6  
## 1) Learn Enough HTML to Be Dangerous, in which all HTML is written by hand, doesn’t cover the form tag. Why not?  

 # Section 7  
## 1) By hitting the URL /users/new?admin=1, confirm that the admin attribute appears in the params debug information.  

 # Section 8  
## 1) Confirm by changing the minimum length of passwords to 5 that the error message updates automatically as well.
How does the URL on the unsubmitted signup form (Figure 7.12) compare to the URL for a submitted signup form (Figure 7.18)? Why don’t they match? 
