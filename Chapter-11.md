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
