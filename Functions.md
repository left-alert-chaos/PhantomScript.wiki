# Defining Functions
Functions are defined with the `function` keyword. Unlike other languages, PhantomScript does not use parentheses for syntax. Instead, all functions are keywords and end up looking like shell commands. Example:

``` PhantomScript
function foo
    print "hi"
end

foo
```

The above example creates a function called `foo` that prints "hi" to the console. It then calls the function.

# Arguments
## Syntax
To require and name arguments, you just type argument names after the function name. Example:

``` PhantomScript
function foo string
    print $string
end

foo "Hello, World!"
```

The above example creates a function called `foo` that takes one argument called `string` and prints the `string`. The function is then called.

## Namespaces
Since functions don't have their own namespaces, they just use their owner's variables. This includes arguments: **if an argument has the same name as an existing variable, the existing variable will be overwritten.** Argument variables are not deleted when functions complete. See *Namespaces and Sandboxing*.