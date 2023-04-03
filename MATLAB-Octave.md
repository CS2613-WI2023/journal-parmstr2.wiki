# Syntax & Semantics  
The Syntax & Semantics of MATLAB was wholly unique in it's approach as compared to the other languages we have covered. A good and quick example of what I mean is to look at it's approach to storing values. Most programming languages require you to declare a variable to then store a value in that variable. MATLAB on the other hand does not require this at all. If no variable is specified MATLAB automatically stores the value in a default variable named ans. That's not to say that you can't declare a variable name to make it easier to recall data however. For an example of this behaviour lets look at the following code.
```matlab
readmatrix("filename.csv")
tbl = readmatrix("filename.csv")
```
While functionally these will give the same result the top line will store the matrix in the variable ans while the second line will store the matrix in a variable named tbl. Why does this matter you may ask? The answer is simple really this unique behaviour allows for much simpler coding especially around mathematical functions where we may only care about the value of an equation for 1 line of code. Lets use the following as an example for this.  
```matlab
2+4
6+ans
ans^2
```  
In this example we can quickly use the ans variable to fill in the missing piece of each next equation. If we were to try and do this in a language like say python we would have to do something that looks like this.  
```python
first = 4 + 2
first = 6 + first
first = first**2
```  
While it's not outrageously more convoluted it's clear that MATLAB has the more concise code. You should also consider that this is just 3 lines of code. There is no telling just how much more convoluted a larger program could get.  
  
Another feature unique to MATLAB is it's method for printing answers. Most languages require you to specifically state that you want to print a value out using a function of some variety. MATLAB on the other hand will automatically print out any lines that do not end with a semicolon. Looking back at our quick math example that means that every line would be automatically outputting it's answer like so...
```matlab
2+4     % ans = 6
6+ans   % ans = 12
ans^2   % ans = 144
```  
  
Functions are unique  
  
User base  
# Data Structures and Libraries  
# Supported Paradigms  
Can create programs using both procedural and object-oriented techniques.  
# Under-the-hood  
# Resources