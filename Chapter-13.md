# 13.1.2  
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
