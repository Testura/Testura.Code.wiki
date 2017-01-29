# Arguments 

- `ValueArgument`
- `VariableArgument`
- `InvocationArgument`
- `ReferenceArgument`
- `ClassInitializationArgument`
- `ArrayInitializationArgument`
- `DictionaryInitializationArgument`
- `TypeOfArgument`
- `ParenthesizedLambdaArgument`
- `BinaryExpressionArgument`

## ValueArgument

### Usage

```c#
Statement.Expression.Invoke("Method", new List<IArgument> { new ValueArgument(1) });
```

### Result

```c#
Method(1);
```

## VariableArgument

### Usage

```c#
Statement.Expression.Invoke("Method", new List<IArgument> { new VariableArgument("myVariable") });
```

### Result

```c#
Method(myVariable);
```


## InvocationArgument

### Usage

```c#
Statement.Expression.Invoke("Method", new List<IArgument> { new InvocationArgument(new MethodReference("Do")) });
```

### Result

```c#
Method(Do());
```

## ReferenceArgument

### Usage

```c#
Statement.Expression.Invoke("Method", new List<IArgument> { new ReferenceArgument(new VariableReference("i", new MemberReference("MyProperty"))) });
```

### Result

```c#
Method(i.MyProperty);
```

## ClassInitializationArgument

### Usage

```c#
Statement.Expression.Invoke("Method", new List<IArgument> { new ClassInitializationArgument(typeof(List<int>))) });
```

### Result

```c#
Method(new List<int>());
```

## ArrayInitializationArgument

### Usage

```c#
Statement.Expression.Invoke("Method", new List<IArgument> { new ArrayInitializationArgument(typeof(int), new List<IArgument>() { new ValueArgument(1), new ValueArgument(2)}) });
```

### Result

```c#
Method(new int[] {1, 2});
```

## DictionaryInitializationArgument

### Usage

```c#
Statement.Expression.Invoke("Method", new List<IArgument> { new DictionaryInitializationArgument<int, int>(new Dictionary<int, IArgument>() { [1] = new ValueArgument(2)})});
```

### Result

```c#
Method(new Dictionary<int,int>{ [1] = 2});
```

## TypeOfArgument

### Usage

```c#
Statement.Expression.Invoke("Method", new List<IArgument> { new TypeOfArgument(typeof(int))});
```

### Result

```c#
Method(typeof(int));
```

## ParenthesizedLambdaArgument

### Usage

```c#
Statement.Expression.Invoke("Method", new List<IArgument> { new ParenthesizedLambdaArgument(Statement.Expression.Invoke(new MethodReference("Do").AsExpression())});
```

### Result

```c#
Method(() => Do());
```

## BinaryExpressionArgument`

### Usage

```c#
Statement.Expression.Invoke("Method", new List<IArgument> { new BinaryExpressionArgument(new MathBinaryExpression(new ConstantReference(1), new ConstantReference(2), MathOperators.Add ))});
```

### Result

```c#
Method(1+2);
```