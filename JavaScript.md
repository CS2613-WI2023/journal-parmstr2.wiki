# Syntax & Semantics  
The Syntax & Semantics of JavaScript is oddly unique given it's name. What I mean by that is one might expect the language to look something like the language Java. This couldn't be farther from the truth however. While the languages do share some similarities, such as being object oriented (Which will be discussed more later) there structures and declarations are different in execution. For a good example of this we can look at functions. JavaScript has at least three ways to declare a function. Mind you 2 of them are very similar but regardless all 3 are as valid as the others. First we have what I would say is the normal way of declaring a function. This breaks down into 2 sections, function declaration and function expression. They are slightly different but ultimately the result is the same.  
```JavaScript
// Function declaration
function plus(x, y) {
    return x + y;
}

// Function expression
const plus = function(x, y) {
    return x + y;
}
```
In both of these cases to use the function we would call the function normally and pass it the required arguments like so...
```JavaScript
console.log(plus('2,3'));
//Output would be: 5
```
The last way to make a function is what is referred to as an arrow function. Arrow functions are a more concise way of writing function that don't need a body. The best example I can think of is a function that only has one return.
```JavaScript
const plus = (x, y) => x + y;
```
This function is valid because arrow function have an implied return value for any function that only has one return. Arrow function are also anonymous meaning that they do not require a name to work. The above example assigns it to plus because otherwise you wouldn't be able to call it. It is however still useful if not given a name when using it for things like Promises. You do have to be careful about using arrow functions though. While I said they are a more concise way of writing functions they are not interchangeable. For more information on when and when not to use arrow function vs regular functions see [this page](https://www.freecodecamp.org/news/when-and-why-you-should-use-es6-arrow-functions-and-when-you-shouldnt-3d851d7f0b26/).

# Data Structures and Libraries  
I found Python's four main data structures interesting in their functions, two however turned out to be key for my work. List and dictionaries I found quite interesting to use. Dictionaries especially, I found to be very interesting. The ability to store data with preset keys makes searching for information in the list quite trivial. Their ability to store basically any data type also makes them very versatile. Lists can be found in most languages and python doesn't really do anything to re-invent the wheel so to speak. The main thing that python does exceptionally well with lists is their built in methods. For example having a built in method for sorting was a god send in the assignments and being able to return the index of a given value made certain tasks much simpler.  

# Supported Paradigms  
Python's foundational functions work together in such versatile ways that you can use the language to accomplish virtually any task. The language in recent years has been used largely in the data analyses, website design, task automation and data virtualization. The language has been adopted by many non programmers due to it simple syntax yet powerful function. Python supports both functional and object oriented programming making it incredibly useful for most tasks you can think of. Python's ability to be both declarative and imperative make it a useful language for all stages of programmers. It's ability to have code written out imperatively or in exactly the order specified like step-by-step instructions make it very easy for beginners to pick up. But for expert programmers it more declarative side offers endless variation to solve problems with allowing for new and creative solutions for pre-existing problems that so imperative languages just can't handle. Unlike many languages python does not pass arguments by either value or reference. Rather Python passes arguments by assignment meaning that when you call a function each function argument becomes a variable to which the passed value is assigned. On top of all this Python supports not just inheritance but multi-inheritance and polymorphism. This allows for a much wider variety of coding styles and even means that both overloading and overwriting are available to use.

# Under-the-hood  
Is python a scripting or programming language? The answer to that question is apparently more complicated then I anticipated. The long and short of what I found is that there isn't really much of a distinction between the two these days. Python is an excellent example of this because while it is read line by line by an interpreter and therefore falls mostly under the category of scripting, it is also compiled into bytecode before being executed which greatly resembles a standard programming language. While python cannot access memory like some languages it also doesn't really need to. Python's memory management unlike a language like C is completely automatic. This means that the allocation and freeing of memory is done dynamically without the need for and user input. Python's ability to interface with other languages is nothing to scoff at either. It has built in native support for C and for other languages it has robust solutions for integrating with other languages like C++, Java and go. Python's ability to interface with hardware is quite well fleshed out as well. With it's ability to show content on monitors, get input from the keyboard, handle mouse events, operate with storage devices, interact with cameras, operate with microphones and much more it is truly versatile in it's hardware integration.

# Resources  
### General Knowledge  
https://eloquentjavascript.net/index.html  
https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/  
### Looping Through Arrays  
forEach: https://www.w3schools.com/jsref/jsref_foreach.asp  
map: https://www.w3schools.com/jsref/jsref_foreach.asp  
### Asynchronous Programming
https://javascript.info/async-await  
https://www.youtube.com/watch?v=PoRJizFvM7s
### Reading Files
https://nodejs.dev/en/learn/reading-files-with-nodejs/
### Awaiting Input
https://stackoverflow.com/questions/12042534/node-js-synchronous-prompt  
https://www.codecademy.com/article/getting-user-input-in-node-js  
### String Methods  
https://www.w3schools.com/js/js_string_methods.asp  
https://www.w3schools.com/jsref/jsref_includes.asp  