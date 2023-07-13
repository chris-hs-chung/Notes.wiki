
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

**List Comprehensions**  
* Create a list in one line of code.
```
numbers = [0, 1, 2, 3, 4, 5]
evens = [x * 2 for x in numbers]
print(evens)
```
> [0, 2, 4, 6, 8, 10]  

<br>  


### Python Functions  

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