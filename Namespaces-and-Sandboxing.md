# Namespaces
Namespaces and objects are how PhantomScript manages context. You can make a custom namespace and use it as an object with the `object` keyword. Example:

``` PhantomScript
object foo
    let variable 15
    function foo
        print "hi"
    end
end
```

This example creates an object called `foo` and assigns it the variable `variable` with the value of 15. It then defines a function `foo` that prints "hi" to the console. The function is defined inside of the object, so the object owns it. To run it, you call `foo.foo`.

# Functions
Functions do not have their own namespaces. Instead, they operate in the same namespace as their owners. Most functions are owned by the `main` namespace, so they use it as their variables. When arguments are passed to functions, they overwrite other variables of the same name in the namespace and are not deleted when the function ends. Therefore, if you need to define a lot of variables and are feeling lazy, you can do this:

``` PhantomScript
function definer var1 var2 var3 var4
end

definer "a" "b" "c" "d"
```

The above example creates a function that takes many arguments and uses it to mass-define variables in one line.