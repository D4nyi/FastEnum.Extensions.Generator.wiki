# Rules

## EEG1001: Invalid visibility modifier

### Category
Usage

### Description
Extension generation is disabled, because it has an unsupported visibility modifier.


### Action
Current generation strategy only supports extension generation for enums with `public` or `internal` visibility modifiers.

### Non-compliant code
```csharp
public sealed class ExampleClass
{
    // ...
    
    private enum NonCompliant1
    {
        None = 0
    }
    
    protected enum NonCompliant2
    {
        None = 0
    }
    
    protected internal enum NonCompliant3
    {
        None = 0
    }
}

file enum NonCompliant4
{
    None = 0
}
```

### Compliant code
```csharp
public sealed class ExampleClass
{
    // ...
    
    public enum Compliant1
    {
        None = 0
    }
    
    internal enum Compliant2
    {
        None = 0
    }
}

internal Compliant3
{
    None = 0
}
```

## EEG1002: Invalid backing type

### Category
Usage

### Description
Extension generation is disabled, because it is nested in a generic type.

### Action
Please use one of the following types as backing type: `byte, sbyte, short, ushort, int, uint, long, ulong`.

### Non-compliant code
```csharp
public enum NonCompliant1 : float
{
    None = 0
}

internal enum NonCompliant2 : nuint
{
    None = 0
}
```

### Compliant code
```csharp
public enum Compliant1 : byte
{
    None = 0
}

internal enum Compliant2 : uint
{
    None = 0
}
```

## EEG1003: Invalid nesting type

### Category
Usage

### Description
Extension generation is disabled, because it has multiple parent types

### Action
Please define your enum not inside a generic type.

### Non-compliant code
```csharp
public sealed class ExampleGenericClass<T>
{
    // ...
    
    public enum NonCompliant
    {
        None = 0
    }
}
```

#### Compliant code
```csharp
public sealed class ExampleClass
{
    // ...
    
    public enum Compliant1
    {
        None = 0
    }
}

// Or

public sealed class ExampleGenericClass<T>
{
    // ...
}

internal enum Compliant2
{
    None = 0
}
```

## EEG1004: Multiple nesting type

### Category
Usage

### Description
Extension generation is disabled, because its accessibility modifier is inconsistent with its parent's

### Action
Please define your enum as a standalone type or define the same accessibility modifier as its parent.

### Non-compliant code
```csharp
internal sealed class ExampleClass
{
    // ...
    
    public enum NonCompliant1
    {
        None = 0
    }
}

public sealed class ExampleClass
{
    // ...
    
    internal enum NonCompliant2
    {
        None = 0
    }
}
```

#### Compliant code
```csharp
internal sealed class ExampleClass
{
    // ...
    
    internal enum Compliant1
    {
        None = 0
    }
}

// Or

public sealed class ExampleClass
{
    // ...
    
    public enum Compliant2
    {
        None = 0
    }
}
```

## EEG1005: Empty enum

### Category
Usage

### Description
Extension generation is skipped, because it has no defined members

### Action
Please define at least one member to get a generation output.

### Non-compliant code
```csharp
public enum NonCompliant
{
}
```

#### Compliant code
```csharp
public enum Compliant
{
    None = 0
}
```