# 12.1.1
## 1) Verify that the test suite is still green.   
  ### A: 
              Started with run options --seed 42512   
              40/40: [=================================] 100% Time: 00:00:11, Time: 00:00:11
              Finished in 11.82033s
              40 tests, 185 assertions, 0 failures, 0 errors, 0 skips
              luiz 20:14 :~/sample_app  (password-reset) 

## 2) Why does Table 12.1 list the _url form of the edit named route instead of the _path form? Hint: The answer is the same as for the similar account activations exercise (Section 11.1.1.1).   
   ### A: It's becouse with _path returns a relative path that was needed, while _url returns absolute path.

# 12.1.2  
## 1) Why does the form_for in Listing 12.4 use :password_reset instead of @password_reset?  
   ### A: Use the @ only when call to a model.  

# 12.1.3   
## 1) Submit a valid email address to the form shown in Figure 12.6. What error message do you get?   
  ### A: Wrong number of arguments    
                 #   en.user_mailer.password_reset.subject
                 #
                 def password_reset
                 @greeting = "Hi"
                 mail to: "to@example.org"
## 2) Confirm at the console that the user in the previous exercise has valid reset_digest and reset_sent_at attributes, despite the error. What are the attribute values?  
   ### A: rails c
     >> User.last.reset_digest
     User Load (0.5ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" DESC LIMIT ? [["LIMIT", 1]]
     => "$2a$10$32111IuGm.kpkQOEPjZMju7.hwwRxDwua3PXNY.tcOBdT94euw6y."
     >> User.last.reset_sent_at
     User Load (0.4ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" DESC LIMIT ?  
     [["LIMIT", 1]]
      => Sun, 29 Oct 2017 22:38:46 UTC +00:00  

# 12.2.1  
## 1) Preview the email templates in your browser. What do the Date fields read for your previews?  
  ### A: Yes, as we can see show the date:
      From:
      from@example.com
      To:
      luizfelipebasile@gmail.com
      Date:
      Sun, 29 Oct 2017 22:49:43 +0000
      Subject:
      Password reset
## 2) Submit a valid email address to the new password reset form. What is the content of the generated email in the server log?  
      A: Here is the content:  
      Sent mail to luizfelipebasile@gmail.com (15.8ms)
      Date: Sun, 29 Oct 2017 20:48:54 -0200
      From: from@example.com
      To: luizfelipebasile@gmail.com
      Message-ID: <59f65ad66900f_4b4e112cf54118b@luiz-HP-Pavilion-dv6-Notebook-PC.mail>
      Subject: Password reset
      Mime-Version: 1.0
      Content-Type: multipart/alternative;
      boundary="--==_mimepart_59f65ad666256_4b4e112cf5410f3";
      charset=UTF-8
      Content-Transfer-Encoding: 7bit


      ----==_mimepart_59f65ad666256_4b4e112cf5410f3
      Content-Type: text/plain;
      charset=UTF-8
      Content-Transfer-Encoding: 7bit

      To reset your password click the link below:

      https://sample-app-luiz-felipe.herokuapp.com/password_resets/a1ZsYQXSx2FbGOFPyTLLZA/edit?
      email=luizfelipebasile%40gmail.com

      This link will expire in two hours.

      If you did not request your password to be reset, please ignore this email and
      your password will stay as it is.

      ----==_mimepart_59f65ad666256_4b4e112cf5410f3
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
        <h1>Password reset</h1>

        <p>To reset your password click the link below:</p>

        <a href="https://sample-app-luiz-felipe.herokuapp.com/password_resets/a1ZsYQXSx2FbGOFPyTLLZA/edit?
       email=luizfelipebasile%40gmail.com">Reset password</a>

        <p>This link will expire in two hours.</p>

        <p>
        If you did not request your password to be reset, please ignore this email and
        your password will stay as it is.
       </p>
       </body>
       </html>

       ----==_mimepart_59f65ad666256_4b4e112cf5410f3--

## 3) At the console, find the user object corresponding to the email address from the previous exercise and verify that it has valid reset_digest and reset_sent_at attributes.  
  ### A: Yes it have a valid digest and sent as we can see:
        >> User.last.reset_digest
        User Load (0.3ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" DESC LIMIT ?  [["LIMIT", 1]]
        => "$2a$10$/plB/AI3gXgZaI7b3Cs03.er8v4ieF8t3aIrUeOIZ.aBVa61esoj6"
        >> User.last.reset_sent_at
        User Load (0.4ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" DESC LIMIT ?  [["LIMIT", 1]]
        => Sun, 29 Oct 2017 22:48:53 UTC +00:00

# 12.2.2
## 1) Run just the mailer tests. Are they green?
  ### A: Yes the tests are green:
        Started with run options --seed 2013
        40/40: [=================================] 100% Time: 00:00:04, Time: 00:00:04
        Finished in 4.16032s
        40 tests, 187 assertions, 0 failures, 0 errors, 0 skips
## 2) Confirm that the test goes red if you remove the second call to CGI.escape in Listing 12.12.
   ### A: The test fails 
        FAIL["test_password_reset", UserMailerTest, 2.981045892000111]
        test_password_reset#UserMailerTest (2.98s)
        Expected /michael@example\.com/ to match # encoding: US-ASCII

# 12.3.1
## 1) Follow the link in the email from the server log in Section 12.2.1.1. Does it properly render the form as shown in Figure 12.11?
  ### A: Yes, it renders. 
## 2) What happens if you submit the form from the previous exercise?
  ### A: Occures a problem with the action update. Becouse it not implemented yet.

# 12.3.2 

## 1) Follow the email link from Section 12.2.1.1 again and submit mismatched passwords to the form. What is the error message?
   ### Now validates the form, "The form contains two errors"
## 2) In the console, find the user belonging to the email link, and retrieve the value of the password_digest attribute. Now submit valid matching passwords to the form shown in Figure 12.12. Did the submission appear to work? How did it affect the value of password_digest? Hint: Use user.reload to retrieve the new value.
