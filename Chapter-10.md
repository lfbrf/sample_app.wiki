# 10.1.1 Edit form
## 1)  As noted above, there’s a minor security issue associated with using target="_blank" to open URLs, which is that the target site gains control of what’s known as the “window object” associated with the HTML document. The result is that the target site could potentially introduce malicious content, such as a phishing page. This is extremely unlikely to happen when linking to a reputable site like Gravatar, but it turns out that we can eliminate the risk entirely by setting the rel attribute (“relationship”) to "noopener" in the origin link. Add this attribute to the Gravatar edit link in Listing 10.2.
### This is the change:  
   `<a href="http://gravatar.com/emails" target="_blank" rel="noopener">change</a>`
## 2)  Remove the duplicated form code by refactoring the new.html.erb and edit.html.erb views to use the partial in Listing 10.5, as shown in Listing 10.6 and Listing 10.7. Note the use of the provide method, which we used before in Section 3.4.3 to eliminate duplication in the layout.3 (If you solved the exercise corresponding to Listing 7.27, this exercise won’t work exactly as written, and you’ll have to apply your technical sophistication to resolve the discrepancy. My suggestion is to use the variable-passing technique shown in Listing 10.5 to pass the needed URL from Listing 10.6 and Listing 10.7 to the form in Listing 10.5.)
### Form and edit:  

  <%= form_for(@user, url: yield(:path)) do |f| %>  
    <%= render 'shared/error_messages', object: @user %>  
    <%= f.label :name %>  
    <%= f.text_field :name, class: 'form-control' %>  
    <%= f.label :email %>  
    <%= f.email_field :email, class: 'form-control' %>  
    <%= f.label :password %>  
    <%= f.password_field :password, class: 'form-control' %>  
    <%= f.label :password_confirmation %>  
    <%= f.password_field :password_confirmation, class: 'form-control' %>  
    <%= f.submit yield(:button_text), class: "btn btn-primary" %>  
  <% end %>    
  <% provide(:title, 'Edit user') %>  
  <% provide(:button_text, 'Save changes') %>  
  <% provide(:path, user_path) %>     

###  <div class="row">  
   ### <div class="col-md-6 col-md-offset-3">  
      ###<%= render 'form' %>  
      ###<div class="gravatar_edit">  
        ###<%= gravatar_for @user %>  
        ###< href="http://gravatar.com/emails" target="_blank" rel="noopener">Change<a>  
      ###</div>  
    ###</div>  
  ### </div>  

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
# 10.2.2  
## 1) Why is it important to protect both the edit and update actions?  
### A: Becouse this informations sometimes have precious informations that could be managed only by apropiate user, or in some cases only by administrator.  
## 2) Which action could you more easily test in a browser?   
### A: The edit action.
# 10.2.3
## 1)    Write a test to make sure that friendly forwarding only forwards to the given URL the first time. On subsequent login attempts, the forwarding URL should revert to the default (i.e., the profile page). Hint: Add to the test in Listing 10.29 by checking for the right value of session[:forwarding_url].
### A:
    test "successful edit with friendly forwarding" do
    get edit_user_path(@user)
    log_in_as(@user)
    assert_redirected_to edit_user_url(@user)
    name  = "Foo Bar"
    email = "foo@bar.com"
    patch user_path(@user), params: { user: { name:  name,
                                              email: email,
                                              password:              "",
                                              password_confirmation: "" } }
    assert_not flash.empty?
    assert_redirected_to @user
    @user.reload
    assert_equal name,  @user.name
    assert_equal email, @user.email

    assert_nil session[:forwarding_url]
    log_in_as(@user)
    assert_redirected_to user_url(@user)
    end  
## 2)  Put a debugger (Section 7.1.3) in the Sessions controller’s new action, then log out and try to visit /users/1/edit. Confirm in the debugger that the value of session[:forwarding_url] is correct. What is the value of request.get? for the new action? (Sometimes the terminal can freeze up or act strangely when you’re using the debugger; use your technical sophistication (Box 1.1) to resolve any issues.)   
### A:  
        def new  
          debugger  
        end  
# 10.3.1
1) We’ve now filled in all the links in the site layout. Write an integration test for all the layout links, including the proper behavior for logged-in and non-logged-in users. Hint: Use the log_in_as helper and add to the steps shown in Listing 5.32 .  
### A: The test above work fine.
         def setup  
           @user = users(:michael)  
         end  
      test "layout links for logged-in and non-logged-in users" do  
        get root_path  
        assert_template 'static_pages/home'  
        assert_select "a[href=?]", root_path, count: 2  
        assert_select "a[href=?]", help_path  
        assert_select "a[href=?]", about_path  
        assert_select "a[href=?]", contact_path  
        assert_select "a[href=?]", signup_path  
        assert_select "a[href=?]", login_path  
        log_in_as(@user)  
        get root_path  
        assert_select "a[href=?]", root_path, count: 2  
        assert_select "a[href=?]", help_path  
        assert_select "a[href=?]", about_path  
        assert_select "a[href=?]", contact_path  
        assert_select "a[href=?]", login_path, count: 0  
        assert_select "a[href=?]", users_path  
        assert_select "a[href=?]", logout_path  
        assert_select "a[href=?]", "#", text: "Account"  
        assert_select "a[href=?]", user_path(@user)  
        assert_select "a[href=?]", edit_user_path(@user)  
      end  
# 10.3.2
## 1)  Verify that trying to visit the edit page of another user results in a redirect as required by Section 10.2.2.  
### A:  If this occur the browser redirects to root path  

# n    
## 1)  Confirm at the console that setting the page to nil pulls out the first page of users.  
### A:   
  >> User.paginate(page:nil)   
    User Load (15.6ms)  SELECT  "users".* FROM "users" LIMIT ? OFFSET ?  [["LIMIT", 11], ["OFFSET", 0]]  
  => #<ActiveRecord::Relation [#<User id: 1, name: "Luiz", email: "luizfelipebasile@gmail.com", created_at:   
  "2017-10-23 01:48:01", updated_at: "2017-10-23 01:48:01", password_digest:   
  "$2a$10$n0nk00ZQz05KKzAqTRv7teEAg7oo7z3tjMr8D95Qe.g...", remember_digest: nil, admin: false>, #<User id: 2,   
  name: "Luiz", email: "d@d.com", created_at: "2017-10-23 01:59:14", updated_at: "2017-10-23 02:13:05",   
  password_digest: "$2a$10$p8M9eXLCF/gJf3VkaEesR.WvV725GpV.ZLIdSc1NOce...", remember_digest: nil, admin:   
  false>]>  
  >>   
## 2) What is the Ruby class of the pagination object? How does it compare to the class of User.all?  
### A:  As we can see, use the same class.  
   >> User.paginate(page: nil).class  
  => User::ActiveRecord_Relation  
  >> User.all.class  
  => User::ActiveRecord_Relation  
# 10.3.4
## 1) By commenting out the pagination links in Listing 10.45, confirm that the test in Listing 10.48 goes red.
  A: OK, comenting the  <%= will_paginate %> the test go red as we can see.  
  FAIL["test_index_as_admin_including_pagination_and_delete_links", UsersIndexTest, 2.707178558999658]   
## 2) Q: Confirm that commenting out only one of the calls to will_paginate leaves the tests green. How would you test for the presence of both sets of will_paginate links? Hint: Use a count from Table 5.2.  
### A: Yes, comenting only one of the paginate links we get gren test as we can see.  
    37/37: [=================================] 100% Time: 00:00:02, Time: 00:00:02  
   
  Finished in 2.86011s  
  37 tests, 161 assertions, 0 failures, 0 errors, 0 skips  

# 10.3.5
## 1) Comment out the render line in Listing 10.52 and confirm that the resulting tests are red.  
 ### A: Yes, if we coment, the test display this error:    
  FAIL["test_index_as_admin_including_pagination_and_delete_links", UsersIndexTest, 2.3238673399991967]  
   test_index_as_admin_including_pagination_and_delete_links#UsersIndexTest (2.32s)   

# 10.4.1
## 1) By issuing a PATCH request directly to the user path as shown in Listing 10.56, verify that the admin attribute isn’t editable through the web. To be sure your test is covering the right thing, your first step should be to add admin to the list of permitted parameters in user_params so that the initial test is red.  
### A: In users controller : 
   def user_params  
        params.require(:user).permit(:name, :email, :admin, :password,  
                                     :password_confirmation)  
      end  
  And this is the test:  
      test "should not allow the admin attribute to be edited via the web" do  
      log_in_as(@other_user)  
      assert_not @other_user.admin?  
      patch user_path(@other_user), params: {  
                                      user: { password:              @other_user.password,  
                                              password_confirmation: @other_user.password,  
                                              admin: true } }  
      assert_not @other_user.reload.admin?  
    end  

# 10.4.3 User  
## 1) As the admin user, destroy a few sample users through the web interface. What are the corresponding entries in the server log?   
### A: By comenting out this line  #before_action :admin_user,     only: :destroy   
  in users controller i have a red test:  
    FAIL["test_should_redirect_destroy_when_logged_in_as_a_non-admin", UsersControllerTest, 2.9984284160000243]  
   test_should_redirect_destroy_when_logged_in_as_a_non-admin#UsersControllerTest (3.00s)  
          "User.count" didn't change by 0.  
          Expected: 34  
            Actual: 33  
          test/controllers/users_controller_test.rb:65:in `block in <class:UsersControllerTest>'  
  
    38/38: [=================================] 100% Time: 00:00:03, Time: 00:00:03  
  
  Finished in 3.39325s  
  38 tests, 162 assertions, 1 failures, 0 errors, 0 skips  




