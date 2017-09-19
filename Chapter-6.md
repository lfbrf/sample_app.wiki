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
