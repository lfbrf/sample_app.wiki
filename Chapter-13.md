# 13.1.1
## 1) Using Micropost.new in the console, instantiate a new Micropost object called micropost with content “Lorem ipsum” and user id equal to the id of the first user in the database. What are the values of the magic columns created_at and updated_at?    
### A: As we can see is a null value  
           >>  micropost = Micropost.new(content: "Lorem ipsum", user_id: 1)  
           => #<Micropost id: nil, content: "Lorem ipsum", user_id: 1, created_at: nil, updated_at: nil>  
  
## 2)What is micropost.user for the micropost in the previous exercise? What about micropost.user.name?
### A: This is the results: 
           >> micropost.user
           User Load (0.5ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], 
           ["LIMIT", 1]]
           => nil
           >> micropost.user.name
           NoMethodError: undefined method `name' for nil:NilClass
	   from (irb):3
## 3)Save the micropost to the database. What are the values of the magic columns now?
### A: Its is the current time.
           >> micropost.save
           (0.2ms)  begin transaction
            User Load (0.5ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], 
           ["LIMIT", 1]]
           SQL (0.8ms)  INSERT INTO "microposts" ("content", "user_id", "created_at", "updated_at") VALUES (?, 
           ?, ?, ?)  [["content", "Lorem ipsum"], ["user_id", 1], ["created_at", "2017-11-06 00:37:05.568395"], 
           ["updated_at", "2017-11-06 00:37:05.568395"]]
            (81.3ms)  commit transaction
          => true   

# 13.1.2
## 1) At the console, instantiate a micropost with no user id and blank content. Is it valid? What are the full error messages?  
### A: It is not valid, user and content can`t be blank. and user must exist as we can see. 
       >> micropostblank = Micropost.new(content: "")
       => #<Micropost id: nil, content: "", user_id: nil, created_at: nil, updated_at: nil> 
       >> micropostblank.valid?
       => false
       >> micropostblank.full_errors_full_messages
       NoMethodError: undefined method `full_errors_full_messages' for #<Micropost:0x000000044f2550>
	    from (irb):8
       >> micropostblank.errors.full_messages
       => ["User must exist", "User can't be blank", "Content can't be blank"]
       >>   
## 2) At the console, instantiate a second micropost with no user id and content that’s too long. Is it valid? What are the full error messages?
### A: Its is not valid and show the error:  
       >> longcontent = Micropost.new(content:  
       "more tahn 140 chars...")
       => #<Micropost id: nil, content: "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa...", user_id: nil, 
       created_at: nil, updated_at: nil>
       >> longcontent.valid?
       => false
       >> longcontent.errors_full_messages
        >> longcontent.errors.full_messages
       => ["User must exist", "User can't be blank", "Content is too long (maximum is 140 characters)"]
       >> 
# 13.1.3
## 1) Set user to the first user in the database. What happens when you execute the command micropost = user.microposts.create(content: "Lorem ipsum")?  
### A: Insert the micropost
          >> micropost = user.microposts.create(content: "Lorem ipsum")
          (0.1ms)  begin transaction
          SQL (1.7ms)  INSERT INTO "microposts" ("content", "user_id", "created_at", "updated_at") VALUES (?, ?, 
          ?, ?)  [["content", "Lorem ipsum"], ["user_id", 1], ["created_at", "2017-11-06 01:29:02.858757"], 
          ["updated_at", "2017-11-06 01:29:02.858757"]]
          (206.7ms)  commit transaction
          => #<Micropost id: 2, content: "Lorem ipsum", user_id: 1, created_at: "2017-11-06 01:29:02", 
          updated_at: "2017-11-06 01:29:02">  
## 2) The previous exercise should have created a micropost in the database. Confirm this by running user.microposts.find(micropost.id). What if you write micropost instead of micropost.id?  
### A: 
           >> user.microposts.find(micropost.id)
           Micropost Load (0.8ms)  SELECT  "microposts".* FROM "microposts" WHERE "microposts"."user_id" = ? AND 
           "microposts"."id" = ? LIMIT ?  [["user_id", 1], ["id", 2], ["LIMIT", 1]]
           => #<Micropost id: 2, content: "Lorem ipsum", user_id: 1, created_at: "2017-11-06 01:29:02", 
           updated_at: "2017-11-06 01:29:02">
           >> user.microposts.find(micropost)
           ArgumentError: You are passing an instance of ActiveRecord::Base to `find`. Please pass the id of the 
           object by calling `.id`.
	   from (irb):6  
## 3) What is the value of user == micropost.user? How about user.microposts.first == micropost?
### A: True and false respective
           >> user == micropost.user
           => true
           >> user.microposts.first == micropost
            Micropost Load (0.5ms)  SELECT  "microposts".* FROM "microposts" WHERE "microposts"."user_id" = ? 
           ORDER BY "microposts"."id" ASC LIMIT ?  [["user_id", 1], ["LIMIT", 1]]
           => false
# 13.1.4  
## 1) How does the value of Micropost.first.created_at compare to Micropost.last.created_at?
 ### A: As we can see, the first at are most recently then last.
           >> Micropost.first.created_at
           Micropost Load (2.4ms)  SELECT  "microposts".* FROM "microposts" ORDER BY "microposts"."created_at" 
           DESC LIMIT ?  [["LIMIT", 1]]
           => Mon, 06 Nov 2017 01:29:02 UTC +00:00
           >> Micropost.last.created_at
           Micropost Load (0.9ms)  SELECT  "microposts".* FROM "microposts" ORDER BY "microposts"."created_at" 
           ASC LIMIT ?  [["LIMIT", 1]]
           => Mon, 06 Nov 2017 00:37:05 UTC +00:00
  
## 2) What are the SQL queries for Micropost.first and Micropost.last? Hint: They are printed out by the console.
           >> Micropost.first.created_at
           Micropost Load (2.4ms)  SELECT  "microposts".* FROM "microposts" ORDER BY "microposts"."created_at" 
           DESC LIMIT ?  [["LIMIT", 1]]
           => Mon, 06 Nov 2017 01:29:02 UTC +00:00
           >> Micropost.last.created_at
           Micropost Load (0.9ms)  SELECT  "microposts".* FROM "microposts" ORDER BY "microposts"."created_at" 
           ASC LIMIT ?  [["LIMIT", 1]]
           => Mon, 06 Nov 2017 00:37:05 UTC +00:00
## 3) Let user be the first user in the database. What is the id of its first micropost? Destroy the first user in the database using the destroy method, then confirm using Micropost.find that the user’s first micropost was also destroyed.
### A:     
         >> user = User.new(id:"1")
         => #<User id: 1, name: nil, email: nil, created_at: nil, updated_at: nil, password_digest: nil, 
        remember_digest: nil, admin: false, activation_digest: nil, activated: false, activated_at: nil, 
        reset_digest: nil, reset_sent_at: nil>
        >> user.micropost.first
       NoMethodError: undefined method `micropost' for #<User:0x0000000510be90>
       Did you mean?  microposts
        microposts=
	from (irb):2
       >> user.microposts.first
       Micropost Load (0.4ms)  SELECT "microposts".* FROM "microposts" WHERE "microposts"."user_id" = ? ORDER BY 
       "microposts"."created_at" DESC  [["user_id", 1]]
        => #<Micropost id: 1, content: "Lorem ipsum", user_id: 1, created_at: "2017-11-06 00:37:05", updated_at: 
        "2017-11-06 00:37:05">
        >> user.microposts.find(1)
         Micropost Load (0.7ms)  SELECT  "microposts".* FROM "microposts" WHERE "microposts"."user_id" = ? AND 
         "microposts"."id" = ? ORDER BY "microposts"."created_at" DESC LIMIT ?  [["user_id", 1], ["id", 1], 
        ["LIMIT", 1]]
        => #<Micropost id: 1, content: "Lorem ipsum", user_id: 1, created_at: "2017-11-06 00:37:05", updated_at: 
        "2017-11-06 00:37:05">
        >> user.microposts.destroy
        => nil
        >> user.microposts.find(1)
        Micropost Load (0.4ms)  SELECT  "microposts".* FROM "microposts" WHERE "microposts"."user_id" = ? AND 
        "microposts"."id" = ? ORDER BY "microposts"."created_at" DESC LIMIT ?  [["user_id", 1], ["id", 1], 
        ["LIMIT", 1]]
         => #<Micropost id: 1, content: "Lorem ipsum", user_id: 1, created_at: "2017-11-06 00:37:05", 
        updated_at: "2017-11-06 00:37:05">
        >> user.microposts.destroy(1)
         Micropost Load (0.4ms)  SELECT  "microposts".* FROM "microposts" WHERE "microposts"."user_id" = ? AND 
        "microposts"."id" = ? ORDER BY "microposts"."created_at" DESC LIMIT ?  [["user_id", 1], ["id", 1], 
         ["LIMIT", 1]]
         (0.2ms)  begin transaction
         SQL (0.6ms)  DELETE FROM "microposts" WHERE "microposts"."id" = ?  [["id", 1]]
         (76.7ms)  commit transaction
          => [#<Micropost id: 1, content: "Lorem ipsum", user_id: 1, created_at: "2017-11-06 00:37:05", 
         updated_at: "2017-11-06 00:37:05">]
        >> user.microposts.find(1)
         Micropost Load (0.3ms)  SELECT  "microposts".* FROM "microposts" WHERE "microposts"."user_id" = ? AND 
         "microposts"."id" = ? ORDER BY "microposts"."created_at" DESC LIMIT ?  [["user_id", 1], ["id", 1], 
         ["LIMIT", 1]]
         ActiveRecord::RecordNotFound: Couldn't find Micropost with 'id'=1 [WHERE "microposts"."user_id" = ?]
	 from (irb):8
           
# 13.2.1
## 1) As mentioned briefly in Section 7.3.3, helper methods like time_ago_in_words are available in the Rails console via the helper object. Using helper, apply time_ago_in_words to 3.weeks.ago and 6.months.ago.  
### A: The time display normaly in console:
            >> helper.time_ago_in_words(3.weeks.ago)
            => "21 days"
            >> helper.time_ago_in_words(6.months.ago)
            => "6 months"
## 2) What is the result of helper.time_ago_in_words(1.year.ago)?  
### A: About one year.
           >> helper.time_ago_in_words(1.year.ago)
           => "about 1 year"
### 3) What is the Ruby class for a page of microposts? Hint: Use the code in Listing 13.23 as your model, and call the class method on paginate with the argument page: nil.
### A: The class is ActiveRecord AssociationRelation 

# 13.2.2

## 1) See if you can guess the result of running (1..10).to_a.take(6). Check at the console to see if your guess is right.
### A: Ok
           >> (1..10).to_a.take(6)
           => [1, 2, 3, 4, 5, 6]  
## 2) Is the to_a method in the previous exercise necessary?
### A: No works fine witout it.
## 3) Faker has a huge number of occasionally amusing applications. By consulting the Faker documentation, learn how to print out a fake university name, a fake phone number, a fake Hipster Ipsum sentence, and a fake Chuck Norris fact.
A: It`s easy to use..  
           >> Faker::University.name
           => "Northern Skiles University"
           >> Faker::PhoneNumber.phone_number
           => "764.292.0560"
           >> Faker::Hipster.sentence
           => "Lumbersexual quinoa mumblecore church-key try-hard viral."

# 13.2.3
  
## 1) Comment out the application code needed to change the two ’h1’ lines in Listing 13.28 from green to red.
  A: Yes, the test go red if i coment this two lines in show view:
             <%= gravatar_for @user %>
             <%= @user.name %>
## 2) Update Listing 13.28 to test that will_paginate appears only once. Hint: Refer to Table 5.2.


# 13.3.1  
## 1) Why is it a bad idea to leave a copy of logged_in_user in the Users controller?
### A: Isn`t necessary repeat this copy of code.


13.3.2
## 1) Refactor the Home page to use separate partials for the two branches of the if-else statement.
### A:
        <% if logged_in? %>
          <section class="micropost_form">
          <%= render 'shared/micropost_form' %>
        </section>
        <% else %>
         <section class="user_info">
          <%= render 'shared/user_info' %>
         </section>

# 13.3.3
## 1) Use the newly created micropost UI to create the first real micropost. What are the contents of the INSERT command in the server log?
### A: This is the log.
              SQL (5.6ms)  INSERT INTO "microposts" ("content", "user_id", "created_at", "updated_at") VALUES 
              (?, ?, ?, ?)  [["content", "sdsfg"], ["user_id", 1], ["created_at", "2017-11-07 23:44:16.902562"], 
              ["updated_at", "2017-11-07 23:44:16.902562"]]
              (111.4ms)  commit transaction

## 2) In the console, set user to the first user in the database. Confirm that the values of by Micropost.where("user_id = ?", user.id), user.microposts, and user.feed are all the same. Hint: It’s probably easiest to compare directly using ==.
### A: Works fine
              >> user = User.first
              User Load (0.4ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 
              1]]
              => #<User id: 1, name: "Example User", email: "luiz@railstutorial.org", created_at: "2017-11-07 
              23:28:46", updated_at: "2017-11-07 23:28:46", password_digest: 
              "$2a$10$898TVQFxEhGKT/w1NU/YgucuNXZVFXqC.8GjvFutGaD...", remember_digest: nil, admin: true, 
              activation_digest: "$2a$10$fWk3Y7Tc0bGxUztC/rYy0eLf1oWdAuA26k7tf7KYcLc...", activated: true, 
              activated_at: "2017-11-07 23:28:46", reset_digest: nil, reset_sent_at: nil>
              >> Micropost.where("user_id = ?", user.id) == user.feed
              => true
              >> Micropost.where("user_id = ?", user.id) == user.microposts
             Micropost Load (0.6ms)  SELECT "microposts".* FROM "microposts" WHERE "microposts"."user_id" = ? 
             ORDER BY "microposts"."created_at" DESC  [["user_id", 1]]
              Micropost Load (0.6ms)  SELECT "microposts".* FROM "microposts" WHERE (user_id = 1) ORDER BY 
             "microposts"."created_at" DESC
              => true
              >> user.feed == user.microposts
              Micropost Load (1.4ms)  SELECT "microposts".* FROM "microposts" WHERE (user_id = 1) ORDER BY 
              "microposts"."created_at" DESC
              => true

# 13.3.4

## 1) Create a new micropost and then delete it. What are the contents of the DELETE command in the server log?
### A: This was the log:
             User Load (0.5ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], 
             ["LIMIT", 1]]
             Micropost Load (0.5ms)  SELECT  "microposts".* FROM "microposts" WHERE "microposts"."user_id" = ? 
             AND "microposts"."id" = ? ORDER BY "microposts"."created_at" DESC LIMIT ?  [["user_id", 1], ["id", 
            305], ["LIMIT", 1]]
            (0.1ms)  begin transaction
            SQL (3.7ms)  DELETE FROM "microposts" WHERE "microposts"."id" = ?  [["id", 305]]
## 2) Confirm directly in the browser that the line redirect_to request.referrer || root_url can be replaced with the line redirect_back(fallback_location: root_url). (This method was added in Rails 5.)
### A: Yes, the succes message is flashed. 

# 13.3.5
## 1) For each of the four scenarios indicated by comments in Listing 13.55 (starting with “Invalid submission”), comment out application code to get the corresponding test to red, then uncomment to get back to green.
### A: Worked well, if commented test go red.
## 2) Add tests for the sidebar micropost count (including proper pluralization). Listing 13.57 will help get you started.
### A: Ok, i added @user.microposts.count and 1 micropost respective and it works.
# 13.4.3 
## 1) What happens if you try uploading an image bigger than 5 megabytes?
### A: Shows an alert that can`t update files under 5mb. 
What happens if you try uploading a file with an invalid extension? 
### A: Valid with a flash message

# 13.4.4
Upload a large image and confirm directly that the resizing is working. Does the resizing work even if the image isn’t square?
### A: Yes work fine.

# 13.4.5
Upload a large image and confirm directly that the resizing is working in production. Does the resizing work even if the image isn’t square?
### A: I have problems with my credit card and can`t make my account at aws.
