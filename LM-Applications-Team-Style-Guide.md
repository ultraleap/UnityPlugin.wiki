## Variable & Property Naming

```csharp
public    lowerCamelCase;
protected _lowerCamelCase;
private   _lowerCamelCase;
```

```csharp
private constant ALL_CAPS_WITH_UNDERLINES
```

```csharp
public    lowerCamelCase { get; set; }
protected _lowerCamelCase { get; set; }
private   _lowerCamelCase { get; set; }
```

### Lazy-loaded property pattern
```csharp
// If a lazily-loaded property is itself private, use an alternative name
// for the backing variable to clarify that the property should be used under
// normal circumstances instead of the backing variable.
private Foo _backingMyPrivateLazilyLoadedVariable;
private Foo _myPrivateLazyLoadedVariable {
  get {
    if (_backingMyPrivateLazilyLoadedVariable == null) {
      _backingMyPrivateLazilyLoadedVariable = new Foo();
    }
    return _backingMyPrivateLazilyLoadedVariable;
  }
}
```

## Method Naming

```csharp
public     UpperCamelCase();
protected  lowerCamelCase();
private    lowerCamelCase();
```

## Braces

```csharp
if (condition) {
} else { // else can optionally be on its own line.
}
```

```csharp
do {
} while (condition);
```

```csharp
for (int i = 0; i < count; i++) {
}
```

```csharp
switch (num) {
  case 0:
    break;
  case 1:
    break;
}
```

```csharp
public void Foo() {
}
```

```csharp
public class Bar {
}
```

## Spaces and Parentheses

```csharp
public void Method(int arg1, int arg2) {
}
```

```csharp
if (condition) {
}
```

```csharp
for (int i = 0; i < count; i++) {
}
```

```csharp
callDisMethod(args, args, args);
```

## Indenting

Spaces per tab: 2

Tabs or spaces: Spaces

Starting a new namespace should always indent.


## Unity Inspector Fields

Inspector fields are allowed to be public, but don't need to be.

Favor using [Tooltip] to improve discoverability and documentation.
Favor using [Header] to organize fields by category when relevant.
Favor using [SerializeFIeld] explicitly -- that is, even on public inspector fields.

## Enums

```csharp
enum UpperCamelCase {
  EnumValue0,
  EnumValue1,
}
```

If the integer value of an enum is important, the value must **always** be specified in the enum itself. If the value or relationship between values is not important, they can be omitted.