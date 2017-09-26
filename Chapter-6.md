# Section 1  
### 1) Rails uses a file called schema.rb in the db/ directory to keep track of the structure of the database (called the schema, hence the filename). Examine your local copy of db/schema.rb and compare its contents to the migration code in Listing 6.2.   
     A: I compare them and could see that the difference are in the shema are created thwo more filds, created and updated type date.  
### 2) Most migrations (including all the ones in this tutorial) are reversible, which means we can “migrate down” and undo them with a single command, called db:rollback, After running this command, examine db/schema.rb to confirm that the rollback was successful. (See Box 3.1 for another technique useful for reversing migrations.) Under the hood, this command executes the drop_table command to remove the users table from the database. The reason this works is that the change method knows that drop_table is the inverse of create_table, which means that the rollback migration can be easily inferred. In the case of an irreversible migration, such as one to remove a database column, it is necessary to define separate up and down methods in place of the single change method. Read about migrations in the Rails Guides for more information.   
     A: I make the command rails db:rollback. And them the shema was empty.   
### 3) Re-run the migration by executing rails db:migrate again. Confirm that the contents of db/schema.rb have been restored.  
     A: I run the command and now the shema have all the filds necessary.
# Section 2
### 1) In a Rails console, use the technique from Section 4.4.4 to confirm that User.new is of class User and inherits from ApplicationRecord.    
>> controller = UsersController.new   
=> #<UsersController:0x00000003bddfa0 @_action_has_layout=true, @_routes=nil, @_request=nil, @_response=nil>  
>>  controller.class  
=> UsersController  
>> controller.class.superclass  
=> ApplicationController  
>>   
  
### 2) Confirm that ApplicationRecord inherits from ActiveRecord::Base.   
>> controller.class.superclass.superclass  
=> ActionController::Base  
>>   
# Section 3  
### 1) Confirm that user.name and user.email are of class String.  
    A: >> user.name.class  
       => String   
### 2) Of what class are the created_at and updated_at attributes? 
     A: It`s date time zone,   
    >> user.created_at.class  
    => ActiveSupport::TimeWithZone  
    >> user.updated_at.class  
    => ActiveSupport::TimeWithZone  
# Section 4   
### 1) Find the user by name. Confirm that find_by_name works as well. (You will often encounter this older style of find_by in legacy Rails applications.)   
>> User.find_by(name: "Michael Hartl")  
  User Load (0.4ms)  SELECT  "users".* FROM "users" WHERE "users"."name" = ? LIMIT ?  [["name", "Michael Hartl"], ["LIMIT", 1]]  
=> #<User id: 1, name: "Michael Hartl", email: "mhartl@example.com", created_at: "2017-09-19 19:21:50", updated_at: "2017-09-19 19:21:50">  
>>   
  
### 2) For most practical purposes, User.all acts like an array, but confirm that in fact it’s of class User::ActiveRecord_Relation.  
   >> controller.class.superclass.superclass.superclass.superclass  
   => AbstractController::Base  
### 3) Confirm that you can find the length of User.all by passing it the length method (Section 4.2.3). Ruby’s ability to manipulate objects based on how they act rather than on their formal class type is called duck typing, based on the aphorism that “If it looks like a duck, and it quacks like a duck, it’s probably a duck.”    
    >> User.all.length  
    User Load (0.6ms)  SELECT "users".* FROM "users"  
    => 2  
    >>   
# Section 5
### 1) Update the user’s name using assignment and a call to save.  
    >> user.update_attribute(:name, "El Duderino")  
    (0.2ms)  begin transaction  
     SQL (0.7ms)  UPDATE "users" SET "name" = ?, "updated_at" = ? WHERE "users"."id" = ?  [["name", "El Duderino"],          ["updated_at", "2017-09-19 19:33:19.081045"], ["id", 1]]  
    (59.8ms)  commit transaction  
    => true  
    >> user.name  
    => "El Duderino"   
    >>    
### 2) Update the user’s email address using a call to update_attributes.  
    >> user.update_attribute(:email, "luizfelipebasile@gmail.com")  
    (0.3ms)  begin transaction  
    SQL (0.8ms)  UPDATE "users" SET "email" = ?, "updated_at" = ? WHERE "users"."id" = ?  [["email",    "luizfelipebasile@gmail.com"], ["updated_at", "2017-09-19 19:34:55.844254"], ["id", 1]]  
    (52.9ms)  commit transaction  
    => true  
    >> user.email  
    => "luizfelipebasile@gmail.com"  
    >>   
### 3) Confirm that you can change the magic columns directly by updating the created_at column using assignment and a save. Use the value 1.year.ago, which is a Rails way to create a timestamp one year before the present time.  
    >> user.update_attribute(:created_at, "2016-05-23 19:05:58")  
    (0.2ms)  begin transaction  
    SQL (0.7ms)  UPDATE "users" SET "created_at" = ?, "updated_at" = ? WHERE "users"."id" = ?  [["created_at",  "2016-05-23 19:05:58"], ["updated_at", "2017-09-19 19:37:48.461184"], ["id", 1]]  
    (53.1ms)  commit transaction  
    => true  
    >> user.created_at  
    => Mon, 23 May 2016 19:05:58 UTC +00:00  
    >>   
# Section 6  
### 1) In the console, confirm that a new user is currently valid.  
    >> @user = User.new(name: "Example User", email: "user@example.com")  
    => #<User id: nil, name: "Example User", email: "user@example.com", created_at: nil, updated_at: nil>  
    >> @user.valid?  
    => true  
    >>   

### 2) Confirm that the user created in Section 6.1.3 is also valid.  
    >> user = User.new(name: "Michael Hartl", email: "mhartl@example.com")  
    => #<User id: nil, name: "Michael Hartl", email: "mhartl@example.com", created_at: nil, updated_at: nil>  
    >> user.valid?  
    => true  
    >>   
# Section 7   
### 1) Make a new user called u and confirm that it’s initially invalid. What are the full error messages?  
    => #<User id: nil, name: "", email: "luiz@gmail.com", created_at: nil, updated_at: nil>
    >> u.valid?
    => false

### 2) Confirm that u.errors.messages is a hash of errors. How would you access just the email errors? 
    >> u.errors.full_messages  
    => ["Name can't be blank"]
# Section 8   
### 1) Make a new user with too-long name and email and confirm that it’s not valid.
    >> usuario = User.new(name:"F" * 60, email: "a" * 264 + "@example.com")
    => #<User id: nil, name: "FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF...", email: "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa...", created_at: nil, updated_at: nil>
    >> usuario.valid?
    => false
    >> usuario.errors.full_messages
    => ["Name is too long (maximum is 50 characters)", "Email is too long (maximum is 255 characters)"]
    >>   
  
### 2) What are the error messages generated by the length validation?    
    => ["Name is too long (maximum is 50 characters)", "Email is too long (maximum is 255 characters)"]
# Section 9  
### 1) By pasting in the valid addresses from Listing 6.18 and invalid addresses from Listing 6.19 into the test string area at Rubular, confirm that the regex from Listing 6.21 matches all of the valid addresses and none of the invalid ones.   
     >> user1 = User.new(name: "Example1", email: "example1@example.com")
     => #<User id: nil, name: "Example1", email: "example1@example.com", created_at: nil, updated_at: nil>
     >> user2 = User.new(name: "Example2", email: "example.com")
     => #<User id: nil, name: "Example2", email: "example.com", created_at: nil, updated_at: nil>
     >> user3 = User.new(name: "Example3", email: "example@com")
     => #<User id: nil, name: "Example3", email: "example@com", created_at: nil, updated_at: nil>
     >> user1.valid?
     => true
     >> user2.valid?
     => false
     >> user3.valid?
     => false

### 2) As noted above, the email regex in Listing 6.21 allows invalid email addresses with consecutive dots in the domain name, i.e., addresses of the form foo@bar..com. Add this address to the list of invalid addresses in Listing 6.19 to get a failing test, and then use the more complicated regex shown in Listing 6.23 to get the test to pass.   
     After modificated the model with a new regex the test pass and the console return false to user with 2 dots.
     >> user5 = User.new(name: "Example3", email: "example@example..com")
     => #<User id: nil, name: "Example3", email: "example@example..com", created_at: nil, updated_at: nil>
     >> user5.valid?
     => false

### 3) Add foo@bar..com to the list of addresses at Rubular, and confirm that the regex shown in Listing 6.23 matches all the valid addresses and none of the invalid ones. 
     Ok, in the robular the test don`t pass and in console of app return false for validate.
     After modificated the model with a new regex the test pass and the console return false to user with 2 dots.
     >> user6 = User.new(name: "Example3", email: "foo@bar..com")
     => #<User id: nil, name: "Example3", email: "foo@bar..com", created_at: nil, updated_at: nil>
     >> user6.valid?
     => false  
# Section 10  
### 1) Add a test for the email downcasing from Listing 6.32, as shown in Listing 6.33. This test uses the reload method for reloading a value from the database and the assert_equal method for testing equality. To verify that Listing 6.33 tests the right thing, comment out the before_save line to get to red, then uncomment it to get to green.  
    Yes teh test work only with these lines.
### 2) By running the test suite, verify that the before_save callback can be written using the “bang” method email.downcase! to modify the email attribute directly, as shown in Listing 6.34. 
    Yes it could be.

