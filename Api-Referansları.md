### 2. **E-ticaret Örnekleri** Sayfası İçin:

Mevcut `docs/ECOMMERCE_EXAMPLES.md` dosyasının içeriğini kopyalayabilirsin. GitHub Wiki editöründe yeni sayfa oluştururken bu içeriği yapıştır.

### 3. **API Referansı** Sayfası İçin:

```markdown
# API Referansı

## RuleCompiler<TInput, TOutput>

C# kurallarını derleyen ana sınıf.

### Metodlar

#### CompileAsync(string ruleId, string ruleContent)
```csharp
var compiler = new RuleCompiler<MyInput, MyOutput>();
var compiledRule = await compiler.CompileAsync("rule-id", "Input.Value > 10");
```

#### CheckSyntax(string ruleContent)
```csharp
var errors = compiler.CheckSyntax("Input.Value > 10");
if (errors.Count > 0)
{
    foreach (var error in errors)
    {
        Console.WriteLine($"Error: {error.Title} - {error.Description}");
    }
}
```

## RuleSet<TInput, TOutput>

Kural setlerini yöneten sınıf.

### Metodlar

#### CreateAsync(string ruleId, string predicate, string result, int priority = 0)
```csharp
var ruleSet = await RuleSet.CreateAsync<MyInput, MyOutput>(
    "my-rule",
    "Input.Age >= 18",
    "Output.CanVote = true;",
    priority: 1
);
```

#### ExecuteAsync(TInput input)
```csharp
var result = await ruleSet.ExecuteAsync(input);
if (result.Success)
{
    Console.WriteLine($"Result: {result.Result}");
}
```

## IRuleRepository

Kural depolama işlemleri için arayüz.

### Metodlar

#### CreateAsync(CreateRuleRequest request)
```csharp
var request = new CreateRuleRequest
{
    Name = "VIP Discount",
    Description = "VIP müşteriler için indirim",
    Content = new RuleContent
    {
        PredicateExpression = "Input.CustomerType == \"VIP\"",
        ResultExpression = "Output.Discount = 20;",
        Language = "csharp"
    }
};

var rule = await _ruleRepository.CreateAsync(request);
```

#### ActivateVersionAsync(string ruleId, int version)
```csharp
await _ruleRepository.ActivateVersionAsync(ruleId, 1);
```

## IAuditRepository

Kural çalıştırma audit kayıtları için arayüz.

### Metodlar

#### LogExecutionAsync(RuleExecutionAudit audit)
```csharp
var audit = new RuleExecutionAudit
{
    RuleId = "vip-discount",
    Input = JsonSerializer.Serialize(input),
    Output = JsonSerializer.Serialize(output),
    Success = true,
    ExecutedAt = DateTime.UtcNow
};

await _auditRepository.LogExecutionAsync(audit);
```
```
