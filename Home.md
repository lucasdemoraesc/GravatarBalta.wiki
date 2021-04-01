## Como usar

#### Adicionar pacote
```
dotnet add package GravatarLmc
```

#### Code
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