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
  
MATLAB also take a unique approach to handling function that in my own opinion is somewhat cumbersome. Unlike manly languages where you can create the function in line with the rest of the program, MATLAB makes you create a whole other file under a sperate file type. So if I wanted to make a function to add 2 numbers together as an example, I would first need to create a new file under the directory. Next I would write the function something along the lines of the following
```matlab
function f = add(n, y)
  f= n + y;
end
```
Finally I save this short function with the .m file type allowing me to use the function in my program. While not overly complicated this process is excessive by comparison to many other languages, where I just need to define the function in the same program and then call it in the same manner.
  
# Data Structures and Libraries  
MATLAB has a variety of data structures and an even wider variety of libraries to use. Starting with the data structures of MATLAB it's structures include things like tables, matrixes, vectors, cell arrays and numeric types just to name a few. While I didn't get the to use all the varying types of data structures I found tables and matrixes to be extremely useful. Much of the information I processed while working on the assignments came in the form of either a table or a matrix. The great thing about working with these data types is it is extremely easy to access the data stored in the structure. All you need to do is specify the rows and columns you want and you'll have the data contained in that cell. Note that I also said rows and columns, meaning that you don't need to access one cell at a time you can access multiple. For example if I had the table...  
| 2  | 3  | 4  | 5  | 6  |
|----|----|----|----|----|
| 15 | 34 | 4  | 54 | 84 |
| 37 | 67 | 76 | 5  | 90 |
| 76 | 54 | 7  | 9  | 67 |  
  
and I wanted to access all of rows 2 and 3, all I would need to do is write...  
```matlab
rows = table_name(2:3, :);
```
This was indispensable when reading through csv files. I was able to do equations on all the values of the table at once allowing for much more concise code.  
The list of libraries that you have access to in MATLAB is very extensive. If you can't do something with the already expansive base MATLAB you can almost be certain that there is a library that will suit your needs. One of the libraries that we used for our assignments the curve fitting tool is an excellent example. In essence the curve fitting tool allowed for the plotting of smooth line graphs using scattered x and y points. The library was easy to access and use through MATLAB's software and it did it's job perfectly.  

# Supported Paradigms  
No matter your experience or complexity of your code MATLAB has you covered due to its wide scope. MATLAB supports both object-oriented and procedural program design. By comparison to other object-oriented languages MATLAB is weakly typed. They even state this on their own breakdown of the language compared to other languages which can be found [here](https://www.mathworks.com/help/matlab/matlab_oop/matlab-vs-other-oo-languages.html). [This](https://www.quora.com/What-programming-paradigm-does-MATLAB-follow) article on Quora probably puts things best "MATLAB is a mashup of paradigms but is more optimized towards for imperative and procedural strongly typed operations."  
  
MATLAB uses pass-by-value semantics when passing arguments to functions and returning values from functions. While is some cases pass-by value results in copies of the original values being made in the called function there are advantages to it as well. Quoted from MATLAB themselves on [this](https://www.mathworks.com/help/matlab/matlab_prog/avoid-unnecessary-copies-of-data.html) page "When calling functions you know that the input variables are not modified in the caller's workspace. Therefore, you do not need to make copies of inputs inside a function or at a call site just to guard against the possibility that these values might be modified. Only the variables assigned to returned values are modified. You also avoid the possibility of corrupting workspace variables if an error occurs withing a function that has been passed a variable by reference."  
  
As said by [geeksforgeeks.org](https://www.geeksforgeeks.org/polymorphism-in-matlab/) MATLAB as it supports Object-Oriented programming also the supports Polymorphism. What this means is that you can override it's function to produce new features. For an example of this we can look at the following code provided by geeksforgeeks.org  
```matlab
% Code for polymorphism in MATLAB
classdef ParentClass
	
				methods
	
				function testing(self)
				disp('This is Parent Class');
		end
		
	end
	
end

% Code for polymorphism in MATLAB
classdef ChildClass < ParentClass
	
	methods
	
	% Overriding the ParentClass method
			function testing(self)
			disp('This is ChildClass');
		end
		end
	
end
```
As well as polymorphism, quoted from MATLAB themselves "MATLAB classes support both inheritance of implemented methods from a superclass and the inheritance of interfaces defined by abstract methods in the superclass."  

# Under-the-hood  
Is MATLAB a programming or scripting language? That's a somewhat complicated answer apparently. According to [MATLAB themselves](https://www.mathworks.com/products/matlab/programming-with-matlab.html#:~:text=MATLAB%20is%20a%20high-level,to%20developing%20large-scale%20applications.) "MATLAB is a high-level programming language designed for engineers and scientists that expresses matrix and array mathematics directly." Yet on their [forums](https://www.mathworks.com/matlabcentral/answers/151436-matlab-is-scripting-language-or-programming-language?s_tid=prof_contriblnk) it is stated that "The short answer is MATLAB is a scripting language, with core functions pre-compiled as mex files." So more then anything I guess it comes down to how things are actually implemented. Considering all MATLAB's help forums infer that we are writing scripts I would have to say that it is a scripting language.  
  
MATLAB is not compiled but interpreted. The interpreter reads the code and the runs it through their "JIT accelerator" to optimize the code. What this means is that it removes redundant code and re-orders the commands, if it improves the processing speed. The accelerated code is not written to the disk but only stored in memory so it is debatable if this can be called compiling or not.  
  
Due to MATLAB being a high-level language you do not have access to the memory directly through the language. There is a memory command available to the user that allows them to view information about the memory of the computer and the amount of memory being used by MATLAB but that is as close as you can get to editing the memory allowance. When you assign a numeric or character array to a variable, MATLAB allocates a contiguous block of memory and stores the array data in that block. MATLAB also stores information about the array data, such as its class and dimensions, in a small separate block of memory called a header.  
  
MATLAB interfaces exceptionally well both with other languages and hardware. With MATLAB you can reuse legacy code written in another programming language, create MATLAB powered responsive web sites, or program hardware using error-free embedded C-code generated directly from MATLAB. With MATLAB Engine APIs, you can use MATLAB from within another programming environment. The APIs enable execution of MATLAB commands from within your programming language without starting a desktop session of MATLAB. MATLAB Engine APIs are available for: 
+ C/C++
+ Fortran
+ Java
+ Python
+ COM components and applications including many programs written in languages such as Visual C#® .NET and Visual Basic® .NET  

# Resources  
## General Information  
https://www.mathworks.com/help/matlab/getting-started-with-matlab.html  
https://www.tutorialspoint.com/matlab/index.htm  
## Making functions  
https://www.mathworks.com/help/matlab/matlab_prog/create-functions-in-files.html  
## Object Oriented Programming  
https://www.mathworks.com/help/matlab/matlab_oop/why-use-object-oriented-design.html  
## Mashup of Paradigms
https://www.quora.com/What-programming-paradigm-does-MATLAB-follow  
## Typing
https://www.mathworks.com/help/matlab/matlab_oop/matlab-vs-other-oo-languages.html  
## Passing by value
https://www.mathworks.com/help/matlab/matlab_prog/avoid-unnecessary-copies-of-data.html  
## Supports Polymorphism  
https://www.geeksforgeeks.org/polymorphism-in-matlab/  
## Inheritance  
https://www.mathworks.com/help/matlab/matlab_oop/hierarchies-of-classes-concepts.html  
## Scripting or Programming Language?
https://www.mathworks.com/matlabcentral/answers/151436-matlab-is-scripting-language-or-programming-language?s_tid=prof_contriblnk
## Interpreter  
https://www.mathworks.com/matlabcentral/answers/358105-is-matlab-a-compiler  
## Allocating Memory  
https://www.mathworks.com/help/matlab/matlab_prog/memory-allocation.html  
https://www.mathworks.com/help/matlab/ref/memory.html  
## MATLAB Compatibility  
https://www.mathworks.com/products/matlab/matlab-and-other-programming-languages.html#:~:text=With%20MATLAB®%2C%20you%20can,code%20generated%20directly%20from%20MATLAB.