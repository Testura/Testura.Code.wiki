# Statements 

A statement is the smallest standalone element of an imperative programming language that expresses some action to be carried out. Testura.Code provides a couple of different help classes
to generate statements: 

- `DeclerationStatement` - Declare and assign varilables
- `IterationStatement` - Loops
- `JumpStatement` - Returns
- `SelectionStatement` - If statement
- `ExpressionStatement` - Invocation of methods

They can all be accessed through the static `Statment`-class.

# Declare statements 

## Methods 

- Declare
- Assign
- DeclareAndAssign

## Example 

### Usage

```c#
Statement.Decleration.DeclareAndAssign("testVariable", 1));
```

### Result

```c#
var testVariable = 1;
```

# Iteration statements 

## Methods 

- For (fixed)
- For (references)

## Example 

### Usage

```c#
Statement.Iteration.For(1, 2, "i", BodyGenerator.Create()
```

### Result

```c#
for(inti = 1; i < 2; i++)
{
}
```

# Jump statements 

## Methods 

- ReturnTrue
- ReturnFalse
- Return

## Example 

### Usage

```c#
Statement.Jump.ReturnTrue();;
```

### Result

```c#
return true;
```

# Selection statements 

## Methods 

- If

## Example 

### Usage

```c#
Statement.Selection.If(new ValueArgument(2), new ValueArgument(3), ConditionalStatements.Equal, BodyGenerator.Create()
```

### Result

```c#
if(2 == 3)
{
}
```

# Selection statements 

## Expression statements

- Invoke

## Example 

### Usage

```c#
Statement.Expression.Invoke("myClass", "Do", new List<IArgument> { new ValueArgument(1) })
```

### Result

```c#
myClass.Do(1);
```