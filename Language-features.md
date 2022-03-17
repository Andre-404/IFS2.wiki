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