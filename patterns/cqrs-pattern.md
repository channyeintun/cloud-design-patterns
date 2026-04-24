# CQRS Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ data တွေကို ဖတ်တဲ့အပိုင်း (Read) နဲ့ ပြင်ဆင်တဲ့အပိုင်း (Write/Update) ကို သီးခြားစီ ခွဲထုတ်ပြီး optimization လုပ်တဲ့ **CQRS (Command Query Responsibility Segregation) Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ပြောရရင်တော့ "စာဖတ်တဲ့ စားပွဲနဲ့ စာရေးတဲ့ စားပွဲကို သီးသန့်စီ ခွဲထားလိုက်တာ" မျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

ပုံမှန် CRUD (Create, Read, Update, Delete) architecture မှာဆိုရင် data ဖတ်ဖို့ရော၊ ပြင်ဖို့ရောအတွက် model တစ်ခုတည်းကိုပဲ သုံးလေ့ရှိပါတယ်။

![Diagram that shows a traditional CRUD architecture.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/command-and-query-responsibility-segregation-cqrs-tradition-crud.png)

ဒါပေမဲ့ application က ကြီးမားရှုပ်ထွေးလာတဲ့အခါ ပြဿနာတွေ ရှိလာနိုင်ပါတယ် -
*   **Performance:** Data ဖတ်တဲ့အခါ ရှုပ်ထွေးတဲ့ join တွေ လုပ်ရလို့ နှေးသွားတာမျိုး၊ ဒါမှမဟုတ် data ပြင်နေတုန်း lock မိနေလို့ ဖတ်လို့မရတာမျိုး ဖြစ်တတ်ပါတယ်။
*   **Scalability:** များသောအားဖြင့် system တွေမှာ data ဖတ်တဲ့နှုန်းက ပြင်တဲ့နှုန်းထက် အဆပေါင်းများစွာ ပိုများတတ်ပါတယ်။ Model တစ်ခုတည်းဆိုရင် ဖတ်တဲ့ဘက်ကိုပဲ သီးသန့် scale လုပ်ဖို့ ခက်ခဲပါတယ်။
*   **Security:** ဖတ်ရုံပဲပေးချင်တဲ့ data တွေကို ပြင်တဲ့ model ထဲမှာပါ ပါနေတဲ့အတွက် security ပိုင်းမှာ စီမံရခက်ခဲစေပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

CQRS Pattern က အလုပ်နှစ်ခုကို သီးခြားစီ ခွဲထုတ်ပစ်လိုက်ပါတယ် -
1.  **Commands (Write):** Data ကို update လုပ်မယ့် အပိုင်း (ဥပမာ - Create, Update, Delete)။ ဒါက business logic တွေ၊ validation တွေအပေါ် အဓိက အာရုံစိုက်ပါတယ်။
2.  **Queries (Read):** Data ကို ပြန်ထုတ်ပေးမယ့် အပိုင်း။ ဒါက UI မှာ ပြဖို့အတွက် data တွေကို အမြန်ဆုံးနဲ့ အလွယ်ဆုံး ထုတ်ပေးနိုင်ဖို့ပဲ အာရုံစိုက်ပါတယ်။

#### အခြေခံ CQRS (Shared Data Store)
အခြေခံအားဖြင့် model နှစ်ခု ခွဲလိုက်ပေမဲ့ database တစ်ခုတည်းကိုပဲ သုံးတဲ့ ပုံစံမျိုးပါ။

![Diagram that shows a basic CQRS architecture.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/command-and-query-responsibility-segregation-cqrs-basic.png)

#### အဆင့်မြင့် CQRS (Separate Data Stores)
ဒီမှာတော့ ဖတ်တဲ့ database နဲ့ ပြင်တဲ့ database ကိုပါ သီးခြားစီ ခွဲထားလိုက်တာပါ။ ဥပမာ - ပြင်တဲ့ဘက်မှာ Relational DB (SQL) သုံးပြီး၊ ဖတ်တဲ့ဘက်မှာတော့ အမြန်ဖတ်လို့ရအောင် Document DB (NoSQL) သုံးတာမျိုးပေါ့။

![Diagram that shows a CQRS architecture with separate read data stores and write data stores.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/command-and-query-responsibility-segregation-cqrs-separate-stores.png)

ဒီအခါမှာတော့ Write DB ကနေ Read DB ဆီကို data တွေ synchronize လုပ်ပေးဖို့ (ဥပမာ - Event-driven ပုံစံနဲ့) လိုအပ်ပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Complexity:** စနစ်က ပိုပြီး ရှုပ်ထွေးသွားပါတယ်။ Code တွေ ပိုများလာသလို၊ database နှစ်ခုကြားထဲမှာ data တွေ တူညီနေဖို့ (Sync ဖြစ်ဖို့) ကိုလည်း သေချာကိုင်တွယ်ရပါမယ်။
*   **Eventual Consistency:** Write DB မှာ ပြင်လိုက်တဲ့ data က Read DB ဆီ ရောက်ဖို့ စက္ကန့်ပိုင်းလောက် ကြာနိုင်ပါတယ်။ ဒါကြောင့် user က ပြင်ပြီးပြီးချင်း ပြန်ဖတ်ရင် data အဟောင်းကြီး မြင်နေရနိုင်တာမျိုး (Stale data) ကို လက်ခံနိုင်ရပါမယ်။
*   **Messaging:** Database နှစ်ခုကြား sync လုပ်ဖို့အတွက် message queues တွေ သုံးရလေ့ရှိပြီး အဲဒီမှာ message fail ဖြစ်တာ၊ duplicate ဖြစ်တာတွေကိုပါ ထည့်သွင်းစဉ်းစားရပါမယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Data ဖတ်တဲ့နှုန်းက ပြင်တဲ့နှုန်းထက် အရမ်းများနေပြီး read performance ကို သီးသန့်မြှင့်ချင်တဲ့အခါ။
*   Business logic တွေက အရမ်းရှုပ်ထွေးပြီး model တစ်ခုတည်းနဲ့ ကိုင်တွယ်ရတာ ခက်လာတဲ့အခါ။
*   အသင်းနှစ်သင်းခွဲပြီး တစ်သင်းက logic ပိုင်း၊ တစ်သင်းက UI/Query ပိုင်းကို သီးခြားစီ လုပ်ဆောင်ချင်တဲ့အခါ။

### ဘယ်အချိန်မှာ မသုံးသင့်ဘူးလဲ?

*   System က ရိုးရှင်းပြီး ပုံမှန် CRUD နဲ့တင် လုံလောက်နေတဲ့အခါ။
*   Data တွေက အမြဲတမ်း ချက်ချင်း 100% တစ်ထပ်တည်း ဖြစ်နေဖို့ (Strong Consistency) လိုအပ်တဲ့အခါ။

### Workload Design

CQRS pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | Read နဲ့ Write operation တွေကို ခွဲခြားထားတဲ့အတွက် တစ်ခုချင်းစီရဲ့ လိုအပ်ချက်အလိုက် performance နဲ့ scaling optimization တွေကို သီးခြားစီ လုပ်ဆောင်နိုင်ပါတယ်။ |

### Combine the Event Sourcing and CQRS patterns

CQRS ကို [Event Sourcing pattern](event-sourcing-pattern.md) နဲ့ တွဲဖက်ပြီး သုံးလေ့ရှိပါတယ်။ ဒီနေရာမှာ -
*   **Event Store** က *write model* အဖြစ် အလုပ်လုပ်ပြီး single source of truth ဖြစ်ပါတယ်။
*   **Read Model** ကတော့ အဲဒီ events တွေကနေတစ်ဆင့် materialized views တွေကို တည်ဆောက်ပြီး data retrieval ကို ပိုမြန်အောင် လုပ်ပေးပါတယ်။

ဒီနှစ်ခုကို တွဲသုံးခြင်းအားဖြင့် write performance ကို မြှင့်တင်နိုင်သလို၊ လိုအပ်တဲ့အချိန်မှာ materialized views တွေကို historical events တွေကနေ ပြန်လည် တည်ဆောက်နိုင်တဲ့ အကျိုးကျေးဇူး ရရှိပါတယ်။ ဒါပေမဲ့ complexity ပိုများလာတာနဲ့ eventual consistency ကိစ္စတွေကိုတော့ သေချာကိုင်တွယ်ရပါမယ်။

### Example

အောက်က code ကတော့ CQRS ရဲ့ Read Model နဲ့ Command Model ကို C# နဲ့ ပြထားတဲ့ ဥပမာလေးပါ။

**1. Read Model (ဖတ်ဖို့သက်သက်)**
```csharp
namespace ReadModel {
  public interface IProductsDao {
    ProductDisplay FindById(int productId);
    ICollection<ProductDisplay> FindByName(string name);
    ICollection<ProductInventory> FindOutOfStockProducts();
  }

  public class ProductDisplay {
    public int Id { get; set; }
    public string Name { get; set; }
    public string Description { get; set; }
    public decimal UnitPrice { get; set; }
    public bool IsOutOfStock { get; set; }
    public double UserRating { get; set; }
  }
}
```

**2. Command (ပြင်ဖို့အတွက်)**
```csharp
public class RateProduct : ICommand {
  public Guid Id { get; set; }
  public int ProductId { get; set; }
  public int Rating { get; set; }
  public int UserId { get; set; }
}
```

**3. Command Handler**
```csharp
public class ProductsCommandHandler : ICommandHandler<RateProduct> {
  private readonly IRepository<Product> repository;

  public void Handle (RateProduct command) {
    var product = repository.Find(command.ProductId);
    if (product != null) {
      product.RateProduct(command.UserId, command.Rating);
      repository.Save(product);
    }
  }
}
```

### Related Resources
*   [Event Sourcing pattern](event-sourcing-pattern.md)
*   [Materialized View pattern](materialized-view-pattern.md)
*   [Data partitioning guidance](https://learn.microsoft.com/en-us/azure/architecture/best-practices/data-partitioning)

အချုပ်ပြောရရင် CQRS Pattern ဆိုတာ system ကို ပိုပြီး scale လုပ်ရလွယ်ကူစေဖို့နဲ့ ရှုပ်ထွေးတဲ့ data model တွေကို ရှင်းလင်းသွားအောင် "ဖတ်တာနဲ့ ရေးတာကို လမ်းခွဲပေးလိုက်တဲ့" ထိရောက်တဲ့ နည်းလမ်းတစ်ခု ဖြစ်ပါတယ်။
