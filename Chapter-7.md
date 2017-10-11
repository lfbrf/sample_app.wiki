 
# 1) Visit /about in your browser and use the debug information to determine the controller and action of the params hash.
 ## A:
 controller: static_pages  
 action: about
# 2) In the Rails console, pull the first user out of the database and assign it to the variable user. What is the output of puts user.attributes.to_yaml? Compare this to using the y method via y user.attributes. 
 ## A:  
>> User.count  
   (0.3ms)  SELECT COUNT(*) FROM "users"  
=> 0  
>> User.first  
  User Load (0.4ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" ASC LIMIT ?  [["LIMIT", 1]]  
=> nil  
