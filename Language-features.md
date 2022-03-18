
***
# Program structure

A IFS2 program is made up of a `main.ifs` file and 0 or more files ending with a `.ifs` extension. Each file is made up of 1 or more lines which can contain either declarations or statements. The delimiter `;` is used at the end of each declaration/statement.

# Declarations

In IFS2 there are 3 different types of declarations: variable, function and class declarations.

## Variable declaration
A variable declaration consists of the keyword `var` followed by a identifier that starts with one of following characters: [A-Z][a-z][\_], and can contain [A-Z][a-z][\_][0-9] characters after the first one. There are 2 kinds of variable declarations, module scope and local scope.

### Module scope variables

These variable are declared at the top level of a file and are visible to other modules, these variables are modifiable in the file they are declared in, but are treated as read-only when accessed from different files.

### Local variables

Local variables are variables declared inside a scope, their lifetime is dictated by the scope, and they are no longer accessible once outside of scope. The exception here are closures, which captures local variables declared outside of a function which that function uses.

## Function declaration

A function declaration consists of a the keyword `func` followed by a identifier, parameters and then the function body. Example:
```
func function(parameter1, parameter2){
    var localVariable = parameter1;
}
```
Functions can be declared in both module and local scope and are considered first class values, meaning they can be stored in variables. Example:
```
func function(parameter1, parameter2){
    var localVariable = parameter1;
}

var moduleScopeVariable = function;
```

## Class declarations
Class declaration consists of the keyword `class` followed by a identifier optionally a `:` character and the name of a class they inherit from, and then the class body, which consists of 0 or more methods. Example:
```
class parent{
    //this is a constructor, a constructor is a method that has the same name as the class it's declared in
    parent(parameter1){
        this.property = parameter1;
    }
    method1(){
        return this.property;
    }
}
class child : parent{
    child(parameter1){
        //calls the parent constructor
        super.parent();
    }
}
```

### Methods

Methods are function declared inside a class body, they have access to other properties of a class instance through `this` keyword, which refers to the instance that's called the method, they also have access to methods of their parent through the `super` keyword. Methods that have the same name as the class they are declared in are considered constructor methods and are called when a instance of said class is created, a class cannot have multiple constructors defined. To create a instance of a class use the following syntax: 
```
class klass{
    klass(param1){
        this.property = param1;
    }
}

var instance = klass(8);
```

# Statements
There are 12 different types of statements, and they can be either single or multi line.

## Print statement

Keyword `print` followed by a expression and `;`. Example:
```
print "Hello world";
print "Hello" + " world";
```

## Expression statement

A expression followed by `;`. Example:
```
functionCall();
a = 1;
```

## Block statement

A `{` followed by 0 or more declarations or statements, and ending with `}`. A block creates a new scope. Example:
```
{
   var localVar = 0;
   print localVar;
}
localVar = 0; //error! localVar isn't defined
```

## If statement

`if` keyword followed by a parenthesized expression and a statement, can optionally be followed by a `else` keyword. Example:
```
if(true) print "Evaluated to true";
else if(false){
    var local = "Evaluated to false";
    print local;
}
```

## While statement

`while` keyword followed by a parenthesized expression and a statement. Example:
```
while(true){
    print "Inside a loop!";
}
```

## For and foreach statements

Both of these constructs start with the keyword `for` but are differentiated by what is contained inside the parentheses.

### For statement

Inside the parentheses are 3 expressions, all of which are optional. Those 3 are, in order: initializer, condition and increment. Example:
```
//Standard for loop
for(var i = 0; i < 10; i++){
   print i;
}

//initializer is omitted 
var i = 0;
for(; i < 10; i++){
    print i;
}

//if the condition is omitted, it always evaluates to true
for(var i = 0;;i++){
   print i;
}

//increment is omitted
for(var i = 0; i < 10;){
    print i;
}

//everything omitted, this is the same as a while(true) loop
for(;;){

}
```
It's important to note that the last 3 for loops are all considered dead loops, as they have no exit condition.

### Foreach statement

A foreach loop is used in conjunction with a used defined collection that has defined a `begin` method, which must return a instance that has a defined a `next` method and has a property called `current`. The `next` method must return false if the loop should end, and true otherwise. Example:
```
class iterator{
    iterator(array){
        this.collection = array;
        this.current = nil;
        this.index = 0;
    }
    next(){
        if(index >= arrayLength(this.collection)){
            return false;
        }
        this.current = this.collection[index ++];
        return true;
    }
}
class arrayClass{
    arrayClass(array){
        this.arr = array;
    }
    begin(){
        return iterator(this.arr);
    }
} 
var array = arrayClass([5, 9, 8]);
for(var element : array){
    print element;
}
//Output:
5
9
8
```

## Switch statement

`switch` keyword followed by `{` then 0 or more cases and ending with `}`. Fallthrough will happen if a case doesn't end with a break statement. Example:
```
var c = "a";
switch(c){
    case "a"://fallthrough
    case "b"{
        print letter is either a or b";
        break;
    }
}
```

### Case

Can only appear in a switch statement, `case` keyword followed by either a number or a string and then `:`, followed by 0 or more statements. Statements will be parsed until `}`, `case` or `default` token is found. `default` is a special case whose code will be ran if the value being checked doesn't match any of the defined cases. Example:
```
var c = "a";
switch(c){
    case "a"://fallthrough
    case "b"{
        print "letter is either a or b";
        break;
    }
    case "c":
        print "letter is c";
        break;
    default:
        print "letter not recognized";
        break;
}
```

## Break statement

Keyword `break` followed by `;`. Used in loops or switch statements. Inside of loops it will end the loop when executed, and when encountered in a switch statement it will skip to the end of the switch. Example:
```
for(var i = 0; i < 10; i++){
    if(i%2 == 0) break;
}

switch(5){
    case 5:
        print 5;
        break;
    //this won't be printed since break jumps to the end of the switch statement
    case 6: print 6;
}
```

## Continue statement 

Keyword `continue` followed by `;`. Used for skipping to the next iteration of a loop. Example:
```
//prints all uneven numbers between 0 and 10
for(int i = 0; i < 10; i++){
    if(i%2 == 0) continue;
    print i;
}
```

## Return statement

Keyword `return` followed by either a expression and `;`, or just `;`. Used for returning values from functions, if the expression is omitted it will return `nil`. Example:
```
func add(num1, num2){
    return num1 + num2;
}

func mult(num1, num2){
    return;//returns nil
}

var result = add(5, 1);
print result;
//Output:
//6
```

## Import statement

Keyword `import` followed by the path(relative to the `main.ifs` file) to the file you wish to import. The imported module will have the same name as the file it's contained in. Example:
```
//In test.ifs
func add(num1, num2){
    return num1 + num2;
}

//In main.ifs
import "test"//the file 'test.ifs' is in the same folder as 'main.ifs'

print test::add(5, 7);//:: is the scope resolution operator, it's used to access functions and variables declared in another module

//Output:
//12
```

# Expressions

## Operators

Here are all operators implemented in IFS2, from lowest to highest priority:

* `= += -= *= /= %= &= |= ^=`
* `?:`
* `or` or `||`
* `and` or `&&`
* `|`
* `^`
* `&`
* `== !=`
* `< > >= <=`
* `<< >>`
* `+ -`
* `* / %` 
* `~ - !`
* `++ -- `
* `::`

## Fibers

IFS2 provides 3 keywords to deal with fibers: `fiber`, `run` and `yield`.

### Keyword `fiber`

To create a fiber we use the `fiber` keyword followed by 0 or more parenthesized arguments. Example:
```
var fib = fiber(param1, param2){
    var temp = param1 + param2;      
}
```

### Keyword `run`

In order to switch to another fiber(and in doing so pause the current one) we use the keyword `run` followed by the fiber we want to run and any parameters, when first starting a fiber we need to pass the same amount of arguments as the amount of parameters that are defined when we created that fiber. Note that trying to run a fiber that has finished executing will return `nil`. Example:
```
var fib = fiber(param1, param2){
    var temp = param1 + param2;
    yield temp;
}

var fromFiber = run(fib, 10, 20);//correct, we have passed the required number of arguments
print fromFiber;//30
fromFiber = run(fib);//we don't pass any value since the fiber has already started executing, but since it has also finished execution, it returns nil
print fromFiber;//nil
```

### Keyword `yield`

In order to switch back to a previous fiber(and optionally transfer some value to the fiber we're switching back to) we use yield. Using `yield;` will transfer `nil` to the fiber that's being yielded to. Yield can also be used to pass a value to a resuming fiber. Example:
```
var fib = fiber(param1, param2){
    var temp = param1 + param2;
    var temp2 = yield temp;
    yield temp + temp2;
}

var fromFiber = run(fib, 10, 20);
//fromFiber is now 30
fromFiber = run(fib, 10);
//fromFiber is now 40
```
Special care needs to be taken when resuming a fiber, as running a fiber without passing any value when it's expected can result in undefined behavior. Example:
```
var fib = fiber(param1, param2){
    var temp = param1 + param2;
    var temp2 = yield temp;
    yield temp + temp2;
}

var fromFiber = run(fib, 10, 20);
//fromFiber is now 30
fromFiber = run(fib);//error! temp2 now becomes nil and the next line of code in the fiber will attempt to add 30 and nil, resulting in a runtime error
```