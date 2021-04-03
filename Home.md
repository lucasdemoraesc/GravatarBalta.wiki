## Como usar

#### Adicionar pacote
```
dotnet add package GravatarLmc --version 1.0.0
```

#### Código
```csharp
using GravatarLmc

public class MyClass
{
    public void MyMethod(string email)
    {
        var gravatar = email.ToGravatar();
    }
}
```