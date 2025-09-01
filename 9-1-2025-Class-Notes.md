```
'''

"""
Variables names must follow certain rules
No spaces in the name, do not begin with a number and must be unique.
"""

x = 1 #This is an integer value
name = "Mathew"
y = '1' #This is a string value
pi = 3.14

x = 2

result = pi * x
print(result)

print("The value of 'x' equals",x) #Concatenation need
print("The value of 'name' equals"+name)

'''
'''
#Let the user assign a value to x:
x = input("Enter a value for x:")#Allows for user input
# The int( ) function converts string to integer
x = int(x) #Converts a number that is a string data type into an integer.

answer = 2 + x
print(answer)

base = int(input("What is the length of the base of the triangle?"))
height = int(input("What is the height of the triangle?"))
area = 0.5*base*height
print("The area of the triangle equals:",area)
'''
num1 = 22
num2 = 7
pi = num1/num2
print(pi)
```