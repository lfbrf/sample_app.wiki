## Section 1
### 1) Confirm that Bitbucket renders the Markdown for the README in Listing 3.3 as HTML. 


 A: All the changes in readme display in git.

### 2) By visiting the root route on the production server, verify that the deployment to Heroku succeeded. 

 A: Work fine. https://intense-castle-20534.herokuapp.com

## Section 2
### 1) Generate a controller called Foo with actions bar and baz. 
 A: I have generate the controller by the comand and now can acces the pages http://localhost:3000/foo/bar and http://localhost:3000/foo/baz

### 2) By applying the techniques described in Box 3.1, destroy the Foo controller and its associated actions. 
 A: I run the command and the output was       

   ``remove  app/controllers/foo_controller.rb
       route  get 'foo/baz'
       route  get 'foo/bar'
      invoke  erb
      remove    app/views/foo
      remove    app/views/foo/bar.html.erb
      remove    app/views/foo/baz.html.erb
      invoke  test_unit
      remove    test/controllers/foo_controller_test.rb
      invoke  helper
      remove    app/helpers/foo_helper.rb
      invoke    test_unit
      invoke  assets
      invoke    coffee
      remove      app/assets/javascripts/foo.coffee
      invoke    scss
      remove      app/assets/stylesheets/foo.scss``
  
 So the controller was destroyed.

## Section 3

### 1) You may have noticed some repetition in the Static Pages controller test (Listing 3.24). In particular, the base title, “Ruby on Rails Tutorial Sample App”, is the same for every title test. Using the special function setup, which is automatically run before every test, verify that the tests in Listing 3.30 are still green. (Listing 3.30 uses an instance variable, seen briefly in Section 2.2.2 and covered further in Section 4.4.5, combined with string interpolation, which is covered further in Section 4.2.2.) 

  A: I run the rail tes and all of tests are ok with 6 assertions in all.

### 2) Make a Contact page for the sample app.17 Following the model in Listing 3.15, first write a test for the existence of a page at the URL /static_pages/contact by testing for the title “Contact | Ruby on Rails Tutorial Sample App”. Get your test to pass by following the same steps as when making the About page in Section 3.3.3, including filling the Contact page with the content from Listing 3.40. 
  
  A: Work fine i make all the changes, include the page of contact, the route, and test and now have 8 asserions.

## Section 4

### 1) Adding the root route in Listing 3.41 leads to the creation of a Rails helper called root_url (in analogy with helpers like static_pages_home_url). By filling in the code marked FILL_IN in Listing 3.42, write a test for the root route. 

  A:  Work fine the change taht i make was: 

   test "should get root" do
    get static_pages_home_url
    assert_response :success
  end

### 2) Due to the code in Listing 3.41, the test in the previous exercise is already green. In such a case, it’s harder to be confident that we’re actually testing what we think we’re testing, so modify the code in Listing 3.41 by commenting out the root route to get to red (Listing 3.43). (We’ll talk more about Ruby comments in Section 4.2.1.) Then uncomment it (thereby restoring the original Listing 3.41) and verify that you get back to green. 

  A: First get red and them i have green normaly, work.
