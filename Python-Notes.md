
### Lists
<br>

<br>  

**list.append( item)**  

* Append the item at the back of the list.  
<br>  

**list.remove( item)**  
* Remove the first occurrence of the item.  
<br>  

**list.count( item)**  

* Count of the number of items in the list.  
<br>  

**list.insert(a, b)**  

* Insert item 'b' at index 'a'.  
<br>  

**list. pop()**  

* Pop out last item and return it.  
* An index can be put in the parameter to pop out and return the item at that index.  
<br>  

**list. sort()**  

* Sort a list in ascending order  
* Use `list.sort(reverse = True)` to sort in descending order  
<br>  

**list. index( item)**  
* Returns the index of the item in a list.  
<br>

**List Comprehensions**  
* Create a list in one line of code.
```
numbers = [0, 1, 2, 3, 4, 5]
evens = [x * 2 for x in numbers]
print(evens)
```
> [0, 2, 4, 6, 8, 10]  
<br>  

***  
<br>

### Built-in Python Functions  

<br>

**https://docs.python.org/3/library/functions.html**

<br>  

**range()**  

* range( start, stop, step)
* `list( range(10))` 
  * The list function is used to output [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]  

<br>  

**sorted( list)**  

* Creates a new sorted list.  

<br>  

**zip()**  

* Two or more lists are turned into a single list. Each item is paired into a tuple
```
color = ['blue', 'red', 'white']
shape = ['circle', 'square', 'triangle']
print( list( zip( color, shape)))
```
> [('blue', 'circle'), ('red', 'square'), ('white', 'triangle')]  

<br>  


***

### **Loops**  

<br>

How to control infinite loops:  

* Use `break` to break out of loops.
* Use `continue` to immediately jump to the next iteration in the for or while loop, without completing the other statements that follow.  

<br>  

***

<br>  

### Functions  

<br>

Types of Arguments/ Parameters  
* positional arguments - When the last parameter has a default value, and when the function call doesn't include it, we call the parameters "positional arguments".  
* default arguments - In the function definition, parameters can have default values, which don't have to be included in function calls.
* keyword arguments - In a function call, the parameters can be set to a value using `=`, and they don't have to be in positional order.  

<br>  

***  

### String Methods  

<br>  

**String .format()**  
```
msg1 = 'Fred scored {} out of {} points.'.format(3, 10)
print(msg1)  
```
`Fred scored 3 out of 10 points.`  
<br>

**String. lower()**  
<br>

**String. upper()**  
<br>

**String. title()**  
<br>

**String. strip()**  
* Remove white space or delimiter from the beginning and end of a string.  
<br>

**String. split()**
* Turn a string into a list of items that were split by whitespace.
* It can also be split with a delimiter.  
<br>

**String. find(s)**
* Returns the index of the first occurrence of the string passed into the argument.
* If there is no occurrence, then a -1 is returned. 
<br>

**String. replace(a, b)**  
*'b' replaces any occurrence of 'a' in the string.  
<br>

**" ". join([some_list])**  
* Joins the items in the list by the delimiter.  
<br>

