## Video - https://www.youtube.com/watch?v=wwzhReyKV2Y

## Dependencies 

It refer to object or components that the class needs in order to function properly think of dependencies as the necessary tools or Services a class relies on to perform its tasks. 

Example: 

```c#

public class Hammer 
{
    public void Use ()
    {
        Console.WriteLine("Hammering nails");
    }
}

public class Saw () 
{
    public void Use () 
    {
        Console.WriteLine("Sawing wood.")
    }
}

public class Builder 
{
    private Hammer _hammer;
    private Saw _saw;

    public Builder () 
    {
        _hammer = new Hammer(); // Builder is responsible for creating its dependencies. Here builder depends upon Hammer and saw. So Saw and Hammer are the dependencies of builder
        _saw = new Saw();
    }
}

public void BuildHouse() 
{
    _hammer.Use();
    _saw.Use();
    Console.WriteLine("House built");
}

```


## Dependencies Injection

Dependency injection is a programming technique / design pattern that makes a class independent of its dependencies. This helps you to follow 'SOLID's' dependency inversion and single responsibility principles.

Instead of creating class its own dependencies they are provided from the outside. 

In context of above example, instead of the Builder going out to buy tools someone brings the tools to the Builder this way the Builder can focus on Building without worrying about how to get the tools

## Different types of DI

1. Constructor injection - where dependencies are provided through a class Constructor, ensuring that the class receives all its dependencies at the time of instantiation. 

Example: So in the Constructor you are passing on the tools such as the saw such as the hammer
``` c#
public class MyClass {
    private readonly IDependency _dependency; 
    public MyClass (IDependency dependency) {
        _dependency = dependency;
    }
}
```

### Proper Example (Constructor DI): 

```c#

using System;

public class Hammer 
{
    public void Use ()
    {
        Console.WriteLine("Hammering nails");
    }
}

public class Saw 
{
    public void Use () 
    {
        Console.WriteLine("Sawing wood.");
    }
}

public class Builder 
{
    private Hammer _hammer;  // The underscore is a common C# naming convention for private fields.
    private Saw _saw; // Every Builder object has a private field named _saw and _hammer that can store a reference to a Saw and Hammer object.

    // constructor dependency injection (DI) 

    public Builder (Hammer hammer, Saw saw) 
    {
        _hammer = hammer; 
        _saw = saw;
    }

    public void BuildHouse() 
    {
        _hammer.Use();
        _saw.Use();
        Console.WriteLine("House built");
    }

}

internal class Program 
{
    static void Main (string[] args) 
    {

        Hammer hammer = new Hammer();  // These lines create two objects. Hammer object 
        Saw saw = new Saw();   // These lines create two objects. Saw object
        Builder builder = new Builder(hammer, saw);
        builder.BuildHouse();
        Console.ReadLine();
    }
}

```

Output: 

Hammering nails
Sawing wood.
House built

### Explanation: 

1. Objects are created in Main()

Hammer hammer = new Hammer();
Saw saw = new Saw();

You now have a Hammer object and a Saw object.

2. You pass them to the Builder constructor

Builder builder = new Builder(hammer, saw);

The values of the reference variables hammer and saw are passed into the constructor.

3. The constructor receives them

public Builder(Hammer hammer, Saw saw)

The constructor's parameters now refer to the same objects that were created in Main().

4. The constructor stores them in the fields

_hammer = hammer;
_saw = saw;

The Builder object keeps references to both objects for later use.



2. Setter Injection - Dependencies are assigned to public setter methods, allowing for the injection of dependencies after the object is created or in simple words where dependencies are provided through a property or a method 

Example: 
``` c# 
public class MyClass {
    public IDependency Dependency { private get; set; }
}
```

### Proper Example - 

``` c# 

using System;

public class Hammer 
{
    public void Use ()
    {
        Console.WriteLine("Hammering nails");
    }
}

public class Saw 
{
    public void Use () 
    {
        Console.WriteLine("Sawing wood.");
    }
}

public class Builder 
{

    public Hammer Hammer {get; set;}
    public Saw Saw {get; set;}

    // Setter dependency injection (DI) 



    public void BuildHouse() 
    {
        Hammer.Use();
        Saw.Use();
        Console.WriteLine("House built");
    }

}

internal class Program 
{
    static void Main (string[] args) 
    {

        Hammer hammer = new Hammer();  // Create the dependencies outside
        Saw saw = new Saw();   // Create the dependencies outside
        Builder builder = new Builder();

        builder.Hammer = hammer; // Inject dependencies via Setters
        builder.Saw = saw;   // Inject dependencies via Setters

        builder.BuildHouse();
        Console.ReadLine();
    }
}

```

3. Interface injection -  where dependencies are provided through an interface, requiring the class to implement an interface that exposes a method for injecting the dependency.  

### Example - 

```c#

using System;

public interface IToolUser
{
    void SetHammer (Hammer hammer);
    void SetSaw (Saw saw);
}

public class Hammer 
{
    public void Use ()
    {
        Console.WriteLine("Hammering nails");
    }
}

public class Saw 
{
    public void Use () 
    {
        Console.WriteLine("Sawing wood.");
    }
}

public class Builder: IToolUser
{
    private Hammer _hammer;
    private Saw _saw;

    public void BuildHouse() 
    {
        _hammer.Use();
        _saw.Use();
        Console.WriteLine("House built");
    }

    public void SetHammer (Hammer hammer) 
    {
        _hammer = hammer;
    }

    public void SetSaw (Saw saw) 
    {
        _saw = saw;
    }

}

internal class Program 
{
    static void Main (string[] args) 
    {

        Hammer hammer = new Hammer();  // Create the dependencies outside
        Saw saw = new Saw();   // Create the dependencies outside
        Builder builder = new Builder();

        builder.SetSaw(saw);
        builder.SetHammer(hammer);

        builder.BuildHouse();
        Console.ReadLine();
    }
}

```

Explanation: In this case the builder class implements ITooUser interface which defines methods to set there dependencies. 
The advantage of this is this gave us flexibility.
Dependencies are injected through interface methods, allowing the class to receive its dependencies from an external source.

## Compare Injection methods 

1. Constructor injection - all dependencies are provided at the object creation time which is pretty cool but there are cons to it as well dependencies cannot be changed after object creation.

2. Setter injection -  The pros is that it allows changing dependencies after object creation. 
The cons are dependencies might not be set at object creation time leading to potential null reference exceptions as we have seen right we started running it and we saw it crash because we didn't set the different dependencies that were required.

3. Interface injection - The pros are it provides a clear contract for injecting dependencies through interfaces so all of the advantages of interfaces are in here but the cons are it requires additional interfaces to defined for setting dependencies.

