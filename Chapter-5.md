# Section 1
### 1) It’s well-known that no web page is complete without a cat image. Using the command in Listing 5.4, arrange to download the kitten pic shown in Figure 5.3.8    
   A: Ok i run the comand  curl -o app/assets/images/rails.png -OL https://softcover.s3.amazonaws.com/636/ruby_on_rails_tutorial_4th_edition/images/figures/kitten.jpg   
### 2) Using the mv command, move kitten.jpg to the correct asset directory for images (Section 5.2.1).    
   A: Ok i run the mv command   
### 3) Using image_tag, add kitten.jpg to the Home page, as shown in Figure 5.4. 
   A: Ok i change the home:  
             <%= link_to image_tag("kitten.png", alt: "Rails logo"),'http://rubyonrails.org/' %>
# Section 2
### 1) Using code like that shown in Listing 5.10, comment out the cat image from Section 5.1.1.1. Verify using a web inspector that the HTML for the image no longer appears in the page source.   
	A:Don`t appear, it is commented in the spect too. 
### 2)By adding the CSS in Listing 5.11 to custom.scss, hide all images in the application—currently just the Rails logo on the Home page). Verify with a web inspector that, although the image doesn’t appear, the HTML source is still present.   
	A: Work fine in spector the path of image are display gray like the comment, so don`t display the image.  
# Section 3
### 1) Replace the default Rails head with the call to render shown in Listing 5.18. Hint: For 		convenience, cut the default header rather than just deleting it.  
        A: Ok i make the changes
### 2) Because we haven’t yet created the partial needed by Listing 5.18, the tests should be red. Confirm that this is the case. 
        A: Yes, it is red.
### 3) Create the necessary partial in the layouts directory, paste in the contents, and verify that the tests are now green again.   
        A: Yes, now it’s green.
# Section 4
### 1) As suggested in Section5.2.2, go through the steps to convert the footer CSS from Listing5.17 to Listing5.20 to SCSS by hand.    
footer {
  margin-top: 45px;
  padding-top: 5px;
  border-top: 1px solid #eaeaea;
  color: #777;
  a {
  	color: #555;
  }
    a:hover {
  	color: #222;
  }
  small {
  	float: left;
  }
  ul {
  	float: right;
  	list-style: none;
	li {
  		float: left;
 		 margin-left: 15px;
	}
  }
}   
# Section 5
### 1)It’s possible to use a named route other than the default using the as: option. Drawing inspiration from this famous Far Side comic strip, change the route for the Help page to use helf (Listing 5.29).    
	A:Ok i make the changes.   
### 2) Confirm that the tests are now red. Get them to green by updating the route in Listing 5.28. 
        A:Yes, it is red. i change the controler test and now are green.
### 3) Revert the changes from these exercises using Undo.
	A:Ok i make the cahnges.

# Section 6
### 1) Update the layout links to use the helf route from Listing 5.29. 
	A:Ok i make all changes:   
Routes:  
get  '/help',    to: 'static_pages#help', as: 'helf'  
Test:  
test "should get helf" do
get helf_path
Links:
         <li><%= link_to "Helf",    helf_path %></li>  
### 2) Revert the changes using Undo. 
        A:Ok i back the changes.  
# Section 7   
### 1)In the footer partial, change about_path to contact_path and verify that the tests catch the error. 
	A:Yes the normal test and the integration detect the error.
### 2)It’s convenient to use the full_title helper in the tests by including the Application helper into the test helper, as shown in Listing 5.35. We can then test for the right title using code like Listing 5.36. This is brittle, though, because now any typo in the base title (such as “Ruby on Rails Tutoial”) won’t be caught by the test suite. Fix this problem by writing a direct test of the full_title helper, which involves creating a file to test the application helper and then filling in the code indicated with FILL_IN in Listing 5.37. (Listing 5.37 uses assert_equal <expected>, <actual>, which verifies that the expected result matches the actual value when compared with the == operator.)   
        A:Ok i make the changes.
# Section 8
### 1) Per Table 5.1, change the route in Listing 5.41 to use signup_path instead of users_new_url.   
        A: Ok i make the changes: get signup_path
### 2) The route in the previous exercise doesn’t yet exist, so confirm that the tests are now red. (This is intended to help us get comfortable with the red/green flow of Test Driven Development (TDD, Box 3.3); we’ll get the tests back to green in Section 5.4.2.) 
        A: Ok i have adde the route  get  '/signup',  to: 'users#new' nad work fine.   
# Section 9
### 1) If you didn’t solve the exercise in Section 5.4.1.1, change the test in Listing 5.41 to use the named route signup_path. Because of the route defined in Listing 5.43, this test should initially be green.   
	A: I have make the execrcise, and the test was green.
### 2) In order to verify the correctness of the test in the previous exercise, comment out the signup route to get to red, then uncomment to get to green.  
        A: When i comented the line the errors occur.
### 3) In the integration test from Listing 5.32, add code to visit the signup page using the get method and verify that the resulting page title is correct. Hint: Use the full_title helper as in Listing 5.36. 
        A: Ok i make the changes.