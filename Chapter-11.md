# 11.1.1  
## 1) Verify that the test suite is still green.  
### A: Yes, it`s still green  
    Started with run options --seed 24669  
    38/38: [=================================] 100% Time: 00:00:11, Time: 00:00:11  
    Finished in 11.44614s  
    38 tests, 163 assertions, 0 failures, 0 errors, 0 skips    
    luiz 19:25 :~/sample_app  (account-activation)   
## 2) Why does Table 11.2 list the _url form of the named route instead of the _path form? Hint: We’re going to use it in an email.  
### A: It`s becouse when use email for example, use _url so return the absolute path, but while use a _path return the relative path.   
# 11.1.2
## 1) Verify that the test suite is still green after the changes made in this section.  
### A: Yes it still green     
     Started with run options --seed 10758   
       38/38: [=================================] 100% Time: 00:00:03, Time: 00:00:03   
     Finished in 3.44330s   
     38 tests, 163 assertions, 0 failures, 0 errors, 0 skips      
     luiz 19:58 :~/sample_app  (account-activation)   
## 2) By instantiating a User object in the console, confirm that calling the create_activation_digest method raises a NoMethodError due to its being a private method. What is the value of the user’s activation digest?  
### A: This is the value of digest:   
      >> usuario = User.new  
      => #<User id: nil, name: nil, email: nil, created_at: nil, updated_at: nil, password_digest: nil,   
      remember_digest: nil, admin: false, activation_digest: nil, activated: false, activated_at: nil>   
      >> usuario.create_activation_digest  
      => "$2a$10$2vPTYIiH0x/ruvBknkpwMu.xYpuBZhSHf0AQQdSyarVK.CNNvqr22"  
## 3) In Listing 6.34, we saw that email downcasing can be written more simply as email.downcase! (without any assignment). Make this change to the downcase_email method in Listing 11.3 and verify by running the test suite that it works.  
### A: Ok, i make the changes and the test are ok, as we can see:    
### User.rb file:  
        def downcase_email  
          email.downcase!   
        end  
### Console output:   
        38/38: [=================================] 100% Time: 00:00:03, Time: 00:00:03  
        Finished in 3.57858s  
        38 tests, 163 assertions, 0 failures, 0 errors, 0 skips  
        luiz 20:12 :~/sample_app  (account-activation)   


# 11.2.1  
## 1) At the console, verify that the escape method in the CGI module escapes out the email address as shown in Listing 11.15. What is the escaped value of the string "Don’t panic!"?   
### A: this is the result:  
        Loading development environment (Rails 5.1.2)  
        >> CGI.escape('foo@example.com')  
        => "foo%40example.com"  
        >> CGI.escape('Don`t panic!')  
        => "Don%60t+panic%21"  
# 11.2.2  
## 1) Preview the email templates in your browser. What do the Date fields read for your previews?  
### A: The date for account activation was Tue, 24 Oct 2017 00:05:19 +0000. And the date for reset password was Tue, 24 Oct 2017 00:20:00 +0000   
# 11.2.3  
## 1) Verify that the full test suite is still green.  
### A: Yes it still green:  
         Started with run options --seed 41158  
           2/2: [===================================] 100% Time: 00:00:02, Time: 00:00:02  
         Finished in 2.03853s  
         2 tests, 14 assertions, 0 failures, 0 errors, 0 skips  
         luiz 22:25 :~/sample_app  (account-activation)   
## 2) Confirm that the test goes red if you remove the call to CGI.escape in Listing 11.20.  
### A: Yes, the test go red:  
         2/2: [===================================] 100% Time: 00:00:02, Time: 00:00:02  
         Finished in 2.13692s  
         2 tests, 14 assertions, 1 failures, 0 errors, 0 skips   
## 1) Sign up as a new user and verify that you’re properly redirected. What is the content of the generated email in the server log? What is the value of the activation token?  
   ### A: Activation token:   
            User Load (0.4ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" DESC LIMIT ?  [["LIMIT", 1]]  
            => "$2a$10$G8BgaPP5T1QSBfMr7b3SYejH8kqQYNlBsPqr2vEGUXUtMpj/NiZmS"

   ### This is the console log:  
         UserMailer#account_activation: processed outbound mail in 246.0ms  
         Sent mail to luizfelipebasile@hotmail.com (11.6ms)  
         Date: Tue, 24 Oct 2017 00:31:25 -0200  
         From: from@example.com  
         To: luizfelipebasile@hotmail.com  
         Message-ID: <59eea5fd1e973_e19a971802531a@luiz-HP-Pavilion-dv6-Notebook-PC.mail>  
         Subject: Account activation  
         Mime-Version: 1.0   
         Content-Type: multipart/alternative;  
         boundary="--==_mimepart_59eea5fd1c730_e19a971802523";  
        charset=UTF-8
        Content-Transfer-Encoding: 7bit  
  
        ----==_mimepart_59eea5fd1c730_e19a971802523  
        Content-Type: text/plain;  
        charset=UTF-8  
        Content-Transfer-Encoding: 7bit  
        Hi Luiz,   

           Welcome to the Sample App! Click on the link below to activate your account:  

       http://localhost:3000/account_activations/T_ezfLN6hSEtbvmZJO_GNQ/edit?email=luizfelipebasile%40hotmail.com  

       ----==_mimepart_59eea5fd1c730_e19a971802523  
       Content-Type: text/html;  
       charset=UTF-8  
       Content-Transfer-Encoding: 7bit  

        <!DOCTYPE html>  
         <html>  
          <head>  
            <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />  
               <style>  
                 /* Email styles need to be inline */  
               </style>  
          </head>  

          <body>  
            <h1>Sample App</h1>  

            <p>Hi Luiz,</p>  

            <p>  
              Welcome to the Sample App! Click on the link below to activate your account:  
            </p>  

            <a href="http://localhost:3000/account_activations/T_ezfLN6hSEtbvmZJO_GNQ/edit?email=luizfelipebasile%40hotmail.com">Activate</a>  
          </body>  
       </html>  

        ----==_mimepart_59eea5fd1c730_e19a971802523--  

        Redirected to http://localhost:3000/  
        Completed 302 Found in 1155ms (ActiveRecord: 69.8ms)  

        Started GET "/" for 127.0.0.1 at 2017-10-24 00:31:25 -0200  
        Processing by StaticPagesController#home as HTML  
           Rendering static_pages/home.html.erb within layouts/application  
           Rendered static_pages/home.html.erb within layouts/application (3.8ms)  
           Rendered layouts/_shim.html.erb (0.5ms)  
           Rendered layouts/_header.html.erb (1.4ms)  
           Rendered layouts/_footer.html.erb (0.8ms)  
        Completed 200 OK in 71ms (Views: 68.7ms | ActiveRecord: 0.0ms)  

## 2) Verify at the console that the new user has been created but that it is not yet activated.  
### A: 
         >>  User.last.activated?  
         User Load (0.4ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" DESC LIMIT ?  [["LIMIT", 1]]  
         => false  
# 11.3.1  
## 1) Create and remember new user at the console. What are the user’s remember and activation tokens? What are the corresponding digests?   
### A:  
         >> user.remember_digest  
         => "$2a$10$Nx.9fbSyZNbCEYd6trcOeel3TsQdl3Yyb7yGKZfBH1zSqbdUGl.wa"  
         >> user.remember_token  
         => "Oinp4cNjUP4wlGqzeh9mKA"  
         >> user.activation_token  
         => "Ov-c6CObbw5GmHIeZf0LMA"  
         >> user.activation_digest  
         => "$2a$10$HOhjw53F3YhYpE2ssVq7VOTxKiRCp/uNrrnf9/RxN6HbUqKQjhTKW"  
         >> 

## 2) Using the generalized authenticated? method from Listing 11.26, verify that the user is authenticated according to both the remember token and the activation token.    
        >> user.authenticated?(:remember, user.remember_token)  
        => true  
        >> user.authenticated?(:remember, user.activation_token)  
        => false  
        >>  user.authenticated?(:activation, user.activation_token)  
        => true   
# 11.3.2  
## 1) Paste in the URL from the email generated in Section 11.2.4. What is the activation token?
  ### A: The activation code is bM_KMQ6lUGxh2ycBpDQ93w as we can see below.
        http://localhost:3000/account_activations/bM_KMQ6lUGxh2ycBpDQ93w/edit?email=luizfelipebasile%40hotmail.com.br   
## 2) Verify at the console that the User is authenticated according to the activation token in the URL from the previous exercise. Is the user now activated?  
  ### A: Now The user is activated as we can see:  
        >> usuario = User.find_by(email: "luizfelipebasile@hotmail.com.br");  
        ?> usuario.activated?  
        User Load (0.4ms)  SELECT  "users".* FROM "users" WHERE "users"."email" = ? LIMIT ?  [["email",   
        "luizfelipebasile@hotmail.com.br"], ["LIMIT", 1]]  
         => true  
# 11.3.3   
## 1) In Listing 11.35, the activate method makes two calls to the update_attribute, each of which requires a separate database transaction. By filling in the template shown in Listing 11.39, replace the two update_attribute calls with a single call to update_columns, which hits the database only once. After making the changes, verify that the test suite is still green.   
### A: Yes, when I change the method activate to update_columns(activated: true, activated_at: Time.zone.now) in-user.rb i had a green test as we can see:     
            40/40: [=================================] 100% Time: 00:00:04, Time: 00:00:04  
            Finished in 4.37924s  
            40 tests, 185 assertions, 0 failures, 0 errors, 0 skips  
            luiz 16:42 :~/sample_app  (account-activation)   
## 2) Right now all users are displayed on the user index page at /users and are visible via the URL /users/:id, but it makes sense to show users only if they are activated. Arrange for this behavior by filling in the template shown in Listing 11.40.9 (This uses the Active Record where method, which we’ll learn more about in Section 13.3.3.)    
### A: Ok i make this changes and it works:  
              def index  
                @users = User.where(activated: true).paginate(page: params[:page])  
              end  
             def show  
                @user = User.find(params[:id])  
                redirect_to root_url and return unless @user.activated?  
             end  
## 3) To test the code in the previous exercise, write integration tests for both /users and /users/:id.   

# 11.4   
## 1) Sign up for a new account in production. Did you get the email?  
### A: Yes it works fine. link of heroku   sample-app-luiz-felipe.herokuapp.com 
## 2) Click on the link in the activation email to confirm that it works. What is the corresponding entry in the server log? Hint: Run heroku logs at the command line.
### A: Yes users can activate their accounts with the link  
### This was the log:  
                     2017-10-24T20:26:37.786240+00:00 heroku[router]: at=info method=POST path="/users" 
                     host=sample-app-luiz-felipe.herokuapp.com request_id=fbf709bc-a9a5-40c3-9218-315f002dae4d 
                     fwd="186.212.24.201" dyno=web.1 connect=0ms service=1580ms status=302 bytes=1055 
                     protocol=https
                     2017-10-24T20:26:37.785865+00:00 app[web.1]: I, [2017-10-24T20:26:37.785753 #11]  INFO -- : 
                     [fbf709bc-a9a5-40c3-9218-315f002dae4d] Sent mail to 
                     luizfelipebasileribeirofilho@hotmail.com (1288.1ms)
                     2017-10-24T20:26:37.785908+00:00 app[web.1]: D, [2017-10-24T20:26:37.785853 #11] DEBUG -- : 
                     [fbf709bc-a9a5-40c3-9218-315f002dae4d] Date: Tue, 24 Oct 2017 20:26:36 +0000
                     2017-10-24T20:26:37.785911+00:00 app[web.1]: From: from@example.com
                     2017-10-24T20:26:37.785912+00:00 app[web.1]: To: luizfelipebasileribeirofilho@hotmail.com
                     2017-10-24T20:26:37.785914+00:00 app[web.1]: Message-ID: 
                     <59efa1fc7a539_b26a04a845653@b271f8c7-47c8-41a7-84eb-035ce9639d70.mail>
                     2017-10-24T20:26:37.785914+00:00 app[web.1]: Subject: Account activation
                     2017-10-24T20:26:37.785915+00:00 app[web.1]: Mime-Version: 1.0
                     2017-10-24T20:26:37.785916+00:00 app[web.1]: Content-Type: multipart/alternative;
                     2017-10-24T20:26:37.785917+00:00 app[web.1]:  boundary="--
                     ==_mimepart_59efa1fc7926b_b26a04a8455c4";
                     2017-10-24T20:26:37.785918+00:00 app[web.1]:  charset=UTF-8
                     2017-10-24T20:26:37.785919+00:00 app[web.1]: Content-Transfer-Encoding: 7bit
                     2017-10-24T20:26:37.785920+00:00 app[web.1]: 
                     2017-10-24T20:26:37.785920+00:00 app[web.1]: 
                     2017-10-24T20:26:37.785921+00:00 app[web.1]: ----==_mimepart_59efa1fc7926b_b26a04a8455c4
                     2017-10-24T20:26:37.785922+00:00 app[web.1]: Content-Type: text/plain;
                     2017-10-24T20:26:37.785922+00:00 app[web.1]:  charset=UTF-8
                     2017-10-24T20:26:37.785923+00:00 app[web.1]: Content-Transfer-Encoding: 7bit
                     2017-10-24T20:26:37.785924+00:00 app[web.1]: 
                     2017-10-24T20:26:37.785924+00:00 app[web.1]: 
                     2017-10-24T20:26:37.785925+00:00 app[web.1]: Hi Luiz,
                     2017-10-24T20:26:37.785925+00:00 app[web.1]: 
                     2017-10-24T20:26:37.785926+00:00 app[web.1]: Welcome to the Sample App! Click on the link 
                     below to activate your account:
                     2017-10-24T20:26:37.785927+00:00 app[web.1]: 
                     2017-10-24T20:26:37.785929+00:00 app[web.1]: https://sample-app-luiz-
                     felipe.herokuapp.com/account_activations/f3QnTmZ3fINSRYdHK-uORg/edit?
                     email=luizfelipebasileribeirofilho%40hotmail.com
                     2017-10-24T20:26:37.785930+00:00 app[web.1]: 
                     2017-10-24T20:26:37.785930+00:00 app[web.1]: ----==_mimepart_59efa1fc7926b_b26a04a8455c4
                     2017-10-24T20:26:37.785931+00:00 app[web.1]: Content-Type: text/html;
                     2017-10-24T20:26:37.785931+00:00 app[web.1]:  charset=UTF-8
                     2017-10-24T20:26:37.785932+00:00 app[web.1]: Content-Transfer-Encoding: 7bit
                     2017-10-24T20:26:37.785932+00:00 app[web.1]: 
                     2017-10-24T20:26:37.785932+00:00 app[web.1]: <!DOCTYPE html>
                     2017-10-24T20:26:37.785933+00:00 app[web.1]: <html>
                     2017-10-24T20:26:37.785933+00:00 app[web.1]:   <head>
                     2017-10-24T20:26:37.785934+00:00 app[web.1]:     <meta http-equiv="Content-Type" 
                     content="text/html; charset=utf-8" />
                     2017-10-24T20:26:37.785934+00:00 app[web.1]:     <style>
                     2017-10-24T20:26:37.785935+00:00 app[web.1]:       /* Email styles need to be inline */
                     2017-10-24T20:26:37.785935+00:00 app[web.1]:     </style>
                     2017-10-24T20:26:37.785935+00:00 app[web.1]:   </head>
                     2017-10-24T20:26:37.785936+00:00 app[web.1]: 
                     2017-10-24T20:26:37.785936+00:00 app[web.1]:   <body>
                     2017-10-24T20:26:37.785936+00:00 app[web.1]:     <h1>Sample App</h1>
                     2017-10-24T20:26:37.785937+00:00 app[web.1]: <p>Hi Luiz,</p>
                     2017-10-24T20:26:37.785937+00:00 app[web.1]: 
                     2017-10-24T20:26:37.785937+00:00 app[web.1]: 
                     2017-10-24T20:26:37.785938+00:00 app[web.1]: </p>
                     2017-10-24T20:26:37.785938+00:00 app[web.1]: <p>
                     2017-10-24T20:26:37.785938+00:00 app[web.1]: Welcome to the Sample App! Click on the link 
                    below to activate your account:
                         2017-10-24T20:26:37.785939+00:00 app[web.1]: 
                         2017-10-24T20:26:37.785941+00:00 app[web.1]: </html>


