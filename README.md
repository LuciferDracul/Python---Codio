# Python---Codio

University project, excercises in Python.

NOTES:

print(type() #prints type of object
id() #identifier

The type command returns the data type of the value stored in a variable. Python abbreviates these types: int is an integer, float is a floating point number, str is a string, and bool is a boolean.

a = 5
b = "3"
print(a + int(b))
can use int to convert str therefore it can be used.

---------------------------------------------------------------------------------------------------

end='' #newline, stops print function being outputted on new line
\n 	#escape character, newline
\'	#prints single quote
\"	#prints double quote
\t	#prints a tab (spacing)
\uxxxx	#prints a hexadecimal Unicode character

---------------------------------------------------------------------------------------------------

In Python, boolean value are more than just true and false. False has the numerical value of 0, while true has the numerical value of 1. This is why doing math with a boolean does not give you an error message.

---------------------------------------------------------------------------------------------------

/= works similar to += and -=
True has the value of 1
False has the value of 0

---------------------------------------------------------------------------------------------------

Normal division in Python always returns a float. If you want a whole number, use floor division (//). Floor division does not round up, nor round down. It removes the decimal value from the answer.

---------------------------------------------------------------------------------------------------

Python uses PEMDAS for order of operations: Parentheses, Exponents, Multiplication, Division, Addition, and Subtraction.

---------------------------------------------------------------------------------------------------

import turtle

t = turtle.Turtle()
t.color('red')
t.shape('turtle')
t.pensize(4)
t.speed(1)

t.forward(t)
t.backward(t)
t.rt(t)
t.lt(t)

turtle.mainloop()

---------------------------------------------------------------------------------------------------

#Using the + operator with strings is called concatenation.
#Compound Conditional is when using and & or.
#import random 		random.randint(1, 100) random number between 1 and 100.

---------------------------------------------------------------------------------------------------

NESTLED LOOP:
for row in range(8):
  for column in range(4):
    if row % 2 == 0:
      print("XO", end='')
    else:
      print("OX", end='')
  print("")
  
---------------------------------------------------------------------------------------------------

for outer_loop in range(4):
    for inner_loop in range(4):
        t.forward(50)
        t.rt(90)
    t.forward(100)
for last_loop in range(4):
        t.forward(50)
        t.rt(90)
		
---------------------------------------------------------------------------------------------------

i for i in range(0, 20)

[0:2] slice operator, prints the list at the start : end

my_list[0:len(my_list)]

If no number is used for the starting point in a slice my_list[:2], Python will default to 0. If no number is used for the stopping point my_list[2:], Python will default to the end of the list. Using no numbers on a slice my_list[:], Python will default to 0 for the start and the end of the list as the stopping point. In short, Python will return the entire list.

To see if a value is an element of a list, use the in operator.

.append() adds
.pop() removes the last one on the list (removes based on index, returns value)
.insert() inserts
.remove() removes (based on value, does not return value)
.count() counts how many times an element appears in a list
.index() displays the index of a value
.sort() arranges list in order (by default in ascending order)
.sort(reverse=True)
.reverse() does not sort the list, it reverses in its current form

---------------------------------------------------------------------------------------------------

sum() sum of all int. doesn't work with str
min() smallest number in the list, works with str
max() biggest number in the list

---------------------------------------------------------------------------------------------------

for number in numbers: iterating for as many values there are in the list


numbers = [1, 2, 3, 4]
length = len(numbers)
i = 0

while i < length:
    print(numbers[i])
    i += 1

list_2d = [[1, 2 ,3], [4, 5, 6], [7, 8, 9]]
	print(list[2]) would print the third list
	print(list[0][1]) [element][index]
my_list.append([])

---------------------------------------------------------------------------------------------------

Hexadecimal is a way of representing numbers using a base of 16. The symbols "0 - 9" represent the values zero to nine, and the symbols "a - f" represent the values ten to fifteen. Hexadecimal is often used to denote colors on the web.

---------------------------------------------------------------------------------------------------

import random

numbers = [[random.randint(1, 101) for columns in range(10)] for rows in range(10)]
for row in numbers: #makes the code more readable.
	print(row)

#for removing brackets and commas --
numbers = [[random.randint(1, 101) for columns in range(10)] for rows in range(10)]
for row in numbers:
  for number in row:
    print(f"{number} ", end="") #can add {n..}\t to better format the data
  print()
  
---------------------------------------------------------------------------------------------------

for row in numbers:
  row.sort() #for sorting the inner brackets
  print(row)
  
The 2D list numbers is a list of lists of numbers. Which means sum(numbers) would return an error because the sum function expects a list of numbers. To use sum, max or min you need to use a for loop.

for row in numbers:
  print(sum(row))
  
largest = 0
for row in numbers:
    if max(row) > largest:
    largest = max(row)
print(largest)

---------------------------------------------------------------------------------------------------

with open("example.txt") as f:  #opens file
  line = f.readline()    
  //// 
  print(f.readline()) #prints the line
  //// 
  print(f.read())     #prints the whole text
  ////
  text = f.read()
  print(text)
  ////
  lines = f.readline()
  print(lines)
  ////
  for line in f:
    print(line)
    
my_file = open("filename.txt")
  
<actions using my_file>

my_file.close #to close a file

WRITING TO FILES:
Open mode               Argument value
  Read Only                   "r"
  Write Only                  "w"
  Add to a file(append)       "a"
  Read and Write              "w+"
  
file_name.write(str(20)+\n) #to add

with open ("example2.txt", "w") as f2 #example of writing to a file
f2.write("something")

#REMINDER \n   #is newline

line.split() #splits each word in a line  

---------------------------------------------------------------------------------------------------

.capitalize()		#Capitalises first letter
.find(item)		#searches for specific value and returns position of where it is
.split(separator)	#split
.strip(item)		#returns a trimmed version
.upper()		#CAPITALISES EVERYTHING

---------------------------------------------------------------------------------------------------

(TUPLES) are like list but immutable
(TUPLES) cannot have only one value, must have 2 or more.

---------------------------------------------------------------------------------------------------

{SETS} 		behaves like sets in maths, removes duplicates
.add(item) 	adds item to a set
.remove(item)	Removes item from a set, raises exception if item is not present in the set
.discard(item)	Removes item from a set, does not raise exception
.update(items)	Adds the elements of items to the set

	| 	union of both sets, removes duplicates
	&	Intersection, values which are found in both
	-	Set containing elements in first set, reverse if containing in s2
	^ 	Set containing elements in s1 or 2, but not both
	
---------------------------------------------------------------------------------------------------

Dictionary 	Set of key value pairs
.pop(key)	Removes the key-value pair
.clear()	Empties the dictionary
.copy()		Copies the dictionary

> student = {'name': 'Pete Smith', 'subject': 'ITMB'}
> student['name']
'Pete Smith'
> student['subject']
'ITMB'

> student = {'name': 'Pete Smith', 'subject': 'ITB'}

> student['name'] = 'Joe Brown'
> student['level'] = 'UG'
> student
{'name': 'Joe Brown', 'subject': 'ITMB', 'level': 'UG'}

---------------------------------------------------------------------------------------------------

import random 	#random.randint()
import numpy	#numerical python
import math	#mathematical functions
import request 	#simple HTTP library
import scapy	#send, sniff, dissect and forge network packets
import pwntools	#CTF & exploit development library
import csv	#imports CSV (Comma Separated Value)

---------------------------------------------------------------------------------------------------

.startswith("") - starts with this word
.endswith("") - ends with this word
.strip("") - removes this word from var
.find("this") - find this in the variable
.replace("word",  "for_this")
.upper() - makes everything uppercase
.lower() - makes everything lowercase
.title() - makes first letter of every word capital
.capitalize() - capitalises only the first word.
.isupper() - is upper True/False
.islower() - is lower True/False
", ".join(variable) 	#joins list into ", "

---------------------------------------------------------------------------------------------------

print(id(a) - id returns the object's id.
is and is not - compares objects IDs
== and != - compares values

---------------------------------------------------------------------------------------------------

string1 = "zebra"
string2 = "Zebra"
if string1 < string2:
    print("{} comes before {}".format(string1, string2)) - can add {index}
	
---------------------------------------------------------------------------------------------------

import csv
csv.writer()		#writes
csv.reader()		#reads
writer.writerow		#adds and writes a row
writer.writerows	#writes multiple rows
