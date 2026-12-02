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

2. Setter Injection - Dependencies are assigned to public setter methods, allowing for the injection of dependencies after the object is created or in simple words where dependencies are provided through a property or a method 

Example: 
``` c# 
public class MyClass {
    public IDependency Dependency { private get; set; }
}
```

3. Interface injection -  where dependencies are provided through an interface, requiring the class to implement an interface that exposes a method for injecting the dependency.  


Example (Constructor DI): 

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

    // constructor dependency injection (DI) 

    public Builder (Hammer hammer, Saw saw) 
    {
        _hammer = hammer; 
        _saw = saw;
    }
}

public void BuildHouse() 
{
    _hammer.Use();
    _saw.Use();
    Console.WriteLine("House built");
}

internal class Program 
{
    static void Main (string[] args) 
    {

        Hammer hammer = new Hamer();
        Saw saw = new Saw();
        Builder builder = new Builder(hammer, saw);
        builder.BuildHouse();

        console.ReadLine();
    }
}

```

Output: 

Hammering nails
Sawing wood.
House built