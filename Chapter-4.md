# Section 1
  ## 1) Assign variables city and state to your current city and state of residence. (If residing outside the U.S., substitute the analogous quantities.)  
   A: Work fine as we can see   
>> City = "Guarapuava"  
=> "Guarapuava"  
>> State = "Parana"  
=> "Parana"  
   
## 2) Using interpolation, print (using puts) a string consisting of the city and state separated by a comma and as space, as in “Los Angeles, CA”.  
  A: Work fine as we can see:
>> puts "Los Angeles" + "," + " CA"  
Los Angeles, CA  
=> nil  
>>  
  
## 3) Repeat the previous exercise but with the city and state separated by a tab character.  
  A: Work fine as we can see:  
>> puts "Los Angeles" + "," + "\tCA"  
Los Angeles,	CA  
=> nil  
  
## 4) What is the result if you replace double quotes with single quotes in the previous exercise? 
  A: As we can see don`t work the tab scape.  
>> puts 'Los Angeles' + ',' + '\tCA'  
Los Angeles,\tCA  
=> nil  
>>    
# Section 2  
## 1) What is the length of the string “racecar”?  
  7.  
>> "racecar".length
=> 7

## 2) Confirm using the reverse method that the string in the previous exercise is the same when its letters are reversed.  
  A: Yes, it`s the same.  
>> "racecar".reverse  
=> "racecar"  
>> "racecar".length  
=> 7  
## 3) Assign the string “racecar” to the variable s. Confirm using the comparison operator == that s and s.reverse are equal.  
  A: It`s equal.
>> s = "racecar"  
=> "racecar"  
>> puts "It's a equal!" if s == s.reverse  
It's a equal!  
=> nil  
>>   

## 4) What is the result of running the code shown in Listing 4.9? How does it change if you reassign the variable s to the string “onomatopoeia”? Hint: Use up-arrow to retrieve and edit previous commands.
  A: First the result was:  
>> puts "It's a palindrome!" if s == s.reverse  
It's a palindrome!  
=> nil  
  Second the result was:
>> s = "onomatopeia"  
=> "onomatopeia"  
>> puts "It's a palindrome!" if s == s.reverse  
=> nil  
# Section 3
## 1) By replacing FILL_IN with the appropriate comparison test shown in Listing 4.10, define a method for testing palindromes. Hint: Use the comparison shown in Listing 4.9.  
>> def palindrome_tester(s)  
>> if s == s.reverse  
>> puts "It`s a palindrome!"  
>> else  
?> puts "It`s not a palindorme"  
>> end  
>> end  
=> :palindrome_tester  
>> puts palindrome_tester("racecar")  
It`s a palindrome!  
=> nil  
>> puts palindrome_tester("carrace")  
It`s not a palindorme  
=> nil  
>>  
## 2) By running your palindrome tester on “racecar” and “onomatopoeia”, confirm that the first is a palindrome and the second isn’t.  
>> puts palindrome_tester("racecar")  
It`s a palindrome!  
=> nil  
>> puts palindrome_tester("onomatopeia")  
It`s not a palindorme  
=> nil  
>>   
## 3) By calling the nil? method on palindrome_tester("racecar"), confirm that its return value is nil (i.e., calling nil? on the result of the method should return true). This is because the code in Listing 4.10 prints its responses instead of returning them.
A: Return true.  
>> puts palindrome_tester("racecar").nil?  
It`s a palindrome!  
true  
=> nil  
>>   
# Section 4
## 1) Assign a to be to the result of splitting the string “A man, a plan, a canal, Panama” on comma-space.  
>> a = "A man, a plan, a canal, Panama".split(' ')  
=> ["A", "man,", "a", "plan,", "a", "canal,", "Panama"]  
>> a.third  
=> "a"  
## 2) Assign s to the string resulting from joining a on nothing.   
=> ["A", "man,", "a", "plan,", "a", "canal,", "Panama"]  
>> s.join  
=> "Aman,aplan,acanal,Panama"  
## 3) Split s on whitespace and rejoin on nothing. Use the palindrome test from Listing 4.10 to confirm that the resulting string s is not a palindrome by the current definition. Using the downcase method, show that s.downcase is a palindrome.  
=> ["A", "man,", "a", "plan,", "a", "canal,", "Panama"]  
>> s.join  
=> "Aman,aplan,acanal,Panama"  
## 4) What is the result of selecting element 7 from the range of letters a through z? What about the same range reversed? Hint: In both cases you will have to convert the range to an array.  
>> x = ('a'..'z').to_a  
=> ["a", "b", "c", "d", "e", "f", "g", "h", "i", "j", "k", "l", "m", "n", "o", "p", "q", "r", "s", "t", "u", "v", "w", "x", "y", "z"]  
>> x[6]  
=> "g"  
>> x[6].reverse  
=> "g"  
# Section 5
## 1) Using the range 0..16, print out the first 17 powers of 2.  
>> (0..16).each { |i| puts 2 * i }  
0  
2  
4  
6  
8  
10  
12  
14  
16  
18  
20  
22  
24  
26  
28   
30  
32  
=> 0..16  
## 2) Define a method called yeller that takes in an array of characters and returns a string with an ALLCAPS version of the input. Verify that yeller([’o’, ’l’, ’d’]) returns "OLD". Hint: Combine map, upcase, and join.  
## 3) Define a method called random_subdomain that returns a randomly generated string of eight letters. 
>> def random_subdomain  
>> (0...8).map { (65 + rand(26)).chr }.join  
>> end  
=> :random_subdomain  
>> random_subdomain  
=> "JFZAXYBJ"  
## 4) By replacing the question marks in Listing 4.12 with the appropriate methods, combine split, shuffle, and join to write a function that shuffles the letters in a given string.   
>> var = ('a'..'z').to_a  
=> ["a", "b", "c", "d", "e", "f", "g", "h", "i", "j", "k", "l", "m", "n", "o", "p", "q", "r", "s", "t", "u", "v", "w", "x", "y", "z"]  
>> var = var.shuffle  
=> ["c", "b", "a", "z", "q", "v", "w", "j", "n", "o", "y", "p", "x", "d", "t", "l", "e", "m", "g", "k", "h", "i", "s", "r", "f", "u"]  
>> var = var.join  
=> "cbazqvwjnoypxdtlemgkhisrfu"  

# Section 6   
## 1) Define a hash with the keys ’one’, ’two’, and ’three’, and the values ’uno’, ’dos’, and ’tres’. Iterate over the hash, and for each key/value pair print out "’#{key}’ in Spanish is ’#{value}’".  
    hash = {one: "uno", two: "dos", three: "tres"}  
    hash.each do |key, value|  
    puts "'#{key}' in Spanish is '#{value}'."  
    end  
 
## 4) - Find an online version of the Ruby API and read about the Hash method merge. What is the value of the following expression?  
    { "a" => 100, "b" => 200 }.merge({ "b" => 300 })
    {"a" => 100, "b" => 300}

# Section 7  
## 1) What is the literal constructor for the range of integers from 1 to 10?  

    literal_cnstrct_range = (1..10)  
    => 1..10  
## 2) What is the constructor using the Range class and the new method? Hint: new takes two arguments in this context.
    range = Range.new(1,10)  
    => 1..10  
## 3) - Confirm using the == operator that the literal and named constructors from the previous two exercises are identical.  
    literal_cnstrct_range == range  
    => true  
# Section 8
## 1) What is the class hierarchy for a range? For a hash? For a symbol?
    Range [Class > Module > Object > BasicObject]  
    hash [Integer > Numeric > Object > BasicObject]  
    symbol [Class > Module > Object > BasicObject]  
## 2)Confirm that the method shown in Listing 4.15 works even if we replace self.reverse with just reverse.  
   A: It's ok.
    >> class Word < String  
    >> def palindrome?  
    >> self == reverse  
    >> end  
    >> end  
    => :palindrome?  
    >> s = Word.new("ovo")  
    => "ovo"  
    >> s.palindrome?  
    => true  
# Section 9
## 1)Verify that “racecar” is a palindrome and “onomatopoeia” is not. What about the name of the South Indian language “Malayalam”? Hint: Downcase it first.   
    ?> class String  
    >> def palindrome?  
    >> self == reverse  
    >> end  
    >> end  
    => :palindrome?  
    >> "racecar".palindrome?  
    => true  
    >> "onomatopoeia".palindrome?  
    => false  
    >> "Malayalam".downcase.palindrome?  
    => true  
## 2) Using Listing 4.16 as a guide, add a shuffle method to the String class. Hint: Refer to Listing 4.12. Verify that Listing 4.16 works even if you remove self.
    self.split('').shuffle.join  

# Section 10
## 1) By running the Rails console in the toy app’s directory from Chapter 2, confirm that you can create a user object using User.new.  
    >> User.new  
    => #<User id: nil, name: nil, email: nil, created_at: nil, updated_at: nil>  
## 2) Determine the class hierarchy of the user object.  
    >> user.class  
    => User(id: integer, name: string, email: string, created_at: datetime, updated_at: datetime)  
    >> user.class.superclass  
    => ApplicationRecord(abstract)  
    >> user.class.superclass.superclass  
    => ActiveRecord::Base  
    >> user.class.superclass.superclass.superclass  
    => Object  
    >> user.class.superclass.superclass.superclass.superclass  
    => BasicObject  
    >> user.class.superclass.superclass.superclass.superclass.superclass  
# Section 11 
## 1) In the example User class, change from name to separate first and last name attributes, and then add a method called full_name that returns the first and last names separated by a space. Use it to replace the use of name in the formatted email method.  
    class User  
    attr_accessor :first_name, :last_name, :email  
    def initialize(attributes = {})  
    @first_name = attributes[:first_name]  
    @last_name = attributes[:last_name]  
    @email = attributes[:email]  
    end 
    def formatted_email  
    "#{full_name} <#{@email}>"  
    end  
    def full_name  
    "#{@first_name} #{@last_name}"  
    end  
    end  
## 2)Add a method called alphabetical_name that returns the last name and first name separated by comma-space.
    def alphabetical_name  
    "#{@last_name}, #{@first_name}  
    end  
## 3)Verify that full_name.split is the same as alphabetical_name.split(’, ’).reverse.  
    >> example.full_name.split  
    => ["Robson", "Barbosa"]  
    >> example.alphabetical_name.split(', ').reverse  
    => ["Robson", "Barbosa"]  
    >> example.full_name.split == example.alphabetical_name.split(', ').reverse  
    => true  


