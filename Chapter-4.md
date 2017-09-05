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





