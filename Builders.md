# Builders 

Testura.Code provides two different builders - one for methods and one for classes. 

# Method builder 

## Methods 

- WithParameters
- WithReturnType
- WithAttributes
- WithBody 
- WithSummary
- WithModifiers 

## Example 

### Usage 

```c#
new MethodBuilder("Main")
			.WithParameters(new Parameter("args", typeof(string[])))
			.WithBody(
				BodyGenerator.Create(
					Statement.Expression.Invoke("Console", "WriteLine", new List<IArgument>() { new ValueArgument("Hello world") }).AsStatement(),
					Statement.Expression.Invoke("Console", "ReadLine").AsStatement()
					))
			.WithModifiers(Modifiers.Public, Modifiers.Static)
			.Build()
```

### Result

```c#
public static Main(string[] args)
{
	Console.WriteLine("Hello world");
	Console.ReadLine();
}
```
			
# Class builder

## Methods 

- WithUsings
- WithModifiers
- ThatInheritfrom
- WithAttributes 
- WithFields 
- WithConsturctor 
- WithMethods 
- WithProperties
- Build

## Example 

### Usage 

```c#
var classBuilder = new ClassBuilder("Cat", "Models");
            var @class = classBuilder
                .WithUsings("System")
                .WithProperties(
                    PropertyGenerator.Create(new Property("Name", typeof(string), PropertyTypes.GetAndSet, new List<Modifiers> { Modifiers.Public } )), 
                    PropertyGenerator.Create(new Property("Age", typeof(int), PropertyTypes.GetAndSet, new List<Modifiers> { Modifiers.Public })))
                .WithConstructor(
                    ConstructorGenerator.Create(
                        "Cat",
                        BodyGenerator.Create(
                            Statement.Decleration.Assign("Name", ReferenceGenerator.Create(new VariableReference("name"))),
                            Statement.Decleration.Assign("Age", ReferenceGenerator.Create(new VariableReference("age")))),
                        new List<Parameter> { new Parameter("name", typeof(string)), new Parameter("age", typeof(int)) },
                        new List<Modifiers> { Modifiers.Public }))
                       .Build();
```

### Result

```c#
using System;

namespace Models
{
    public class Cat
    {
        public Cat(string name, int age)
        {
            Name = name;
            Age = age;
        }

        public string Name
        {
            get;
            set;
        }

        public int Age
        {
            get;
            set;
        }
    }
}
```
