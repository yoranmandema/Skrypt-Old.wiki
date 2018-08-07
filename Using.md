# using
The using statement can be used to implement a class so you can use all of it's properties as variables. This is specific to the scope that the statement is used in. Below you can see an example on how to use this feature.
```cs
using System

print("Hello world!")
```

Because we used the statement ```using System``` we got all of its properties, including the print function, as variables. You can also apply this to properties of a class, like so.
```cs
using System.Math

Round(3.14159265359)
```