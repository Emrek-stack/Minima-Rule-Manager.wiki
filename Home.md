# Minima RuleEngine

Minima RuleEngine, .NET 8 için geliştirilmiş güçlü ve esnek bir kural motoru kütüphanesidir. C# kodunu dinamik olarak derleyip çalıştırarak, iş kurallarınızı kod değişikliği yapmadan güncelleyebilirsiniz.

## Özellikler

- **C# Rule Compilation**: Roslyn tabanlı dinamik C# kural derleme
- **SQLite Persistence**: Kural depolama ve versiyonlama
- **Async Support**: Tam async/await desteği
- **Versioning**: Kural versiyonlama ve geri alma
- **Auditing**: Kapsamlı çalıştırma audit kayıtları
- **Import/Export**: JSON tabanlı kural import/export
- **MVC Integration**: Hazır ASP.NET Core MVC örnek uygulama
- **KnockoutJS Frontend**: Tam kural builder UI (Gordios'tan port edildi)

## Hızlı Başlangıç

```bash
dotnet add package Minima.RuleEngine.Core
```

```csharp
using Minima.RuleEngine.Core.Rule;
using Minima.RuleEngine.Core.Models;

public class CustomerInput : RuleInputModel
{
    public int Age { get; set; }
    public bool HasLicense { get; set; }
    public string CustomerType { get; set; } = string.Empty;
}

var compiler = new RuleCompiler<CustomerInput, bool>();
var ruleString = "Input.Age >= 18 && Input.HasLicense == true";
var compiledRule = await compiler.CompileAsync("age-check", ruleString);

var result = compiledRule.Invoke(new CustomerInput { Age = 20, HasLicense = true });