# Cache-Aside Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ application ရဲ့ performance ကို မြှင့်တင်ပေးနိုင်သလို data store တွေဆီ ခဏခဏသွားနေရတာကို သက်သာစေမယ့် **Cache-Aside Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ပြောရရင်တော့ "လိုအပ်တဲ့ data ကို cache ထဲမှာ အရင်ရှာတယ်၊ မရှိမှ မူရင်း data store ဆီက သွားယူပြီး cache ထဲ ပြန်ထည့်ထားတဲ့" ပုံစံမျိုးပါ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Application တွေမှာ data တွေကို မူရင်း data store (ဥပမာ - Database) ဆီကနေ ခဏခဏ လှမ်းဖတ်နေရရင် system က နှေးသွားနိုင်ပါတယ်။ ဒါကို ဖြေရှင်းဖို့ ကျွန်တော်တို့က Cache ကို သုံးကြပါတယ်။ ဒါပေမဲ့ ပြဿနာက cache ထဲက data နဲ့ database ထဲက data နဲ့ တစ်ထပ်တည်း ဖြစ်နေဖို့ (Consistency) ကို ဘယ်လို ကိုင်တွယ်မလဲဆိုတာပါပဲ။ Data store ထဲမှာ data ပြောင်းသွားရင် cache ထဲမှာလည်း လိုက်ပြောင်းဖို့ ဒါမှမဟုတ် အဟောင်းတွေကို ဖျက်ထုတ်ဖို့ နည်းဗျူဟာတစ်ခု လိုအပ်ပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

Cache-Aside pattern က data store နဲ့ cache ကြားမှာ application က ကြားခံအနေနဲ့ အလုပ်လုပ်ပေးတာပါ။ အလုပ်လုပ်ပုံ အဆင့်ဆင့်ကတော့ အခုလိုပါ -

![Diagram that shows the use of the Cache-Aside pattern to read and store data in the cache.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/cache-aside-diagram.svg)

1.  Application က data တစ်ခု လိုအပ်တဲ့အခါ cache ထဲမှာ ရှိမရှိ အရင်စစ်တယ်။
2.  အကယ်၍ cache ထဲမှာ ရှိနေရင် (**Cache Hit**) အဲဒီ data ကိုပဲ တိုက်ရိုက် သုံးလိုက်တယ်။
3.  အကယ်၍ cache ထဲမှာ မရှိရင် (**Cache Miss**) မူရင်း data store ဆီကနေ data ကို သွားယူတယ်။
4.  ယူလာတဲ့ data ကို cache ထဲ ပြန်ထည့်လိုက်ပြီးမှ client ဆီကို ပြန်ပေးလိုက်တယ်။

အကယ်၍ data store ထဲမှာ data ကို update လုပ်လိုက်ရင်တော့ cache ထဲက data ကို ဖျက်ပစ်လိုက်ရပါမယ်။ နောက်တစ်ခါ အဲဒီ data ကို ပြန်ခေါ်တဲ့အခါကျမှ Cache-Aside pattern အတိုင်း database ဆီကနေ အသစ်ပြန်ယူပြီး cache ထဲ ပြန်ထည့်သွားမှာ ဖြစ်ပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Lifetime of Data:** Cache ထဲမှာ data တွေကို ဘယ်လောက်ကြာကြာ ထားမလဲဆိုတာ (Expiration policy) စဉ်းစားရပါမယ်။ အချိန်အရမ်းတိုရင် database ဆီ ခဏခဏ သွားနေရမှာဖြစ်ပြီး၊ အချိန်အရမ်းကြာရင်တော့ data အဟောင်းတွေ (Stale data) ဖြစ်နေနိုင်ပါတယ်။
*   **Evicting Data:** Cache မှာ နေရာအကန့်အသတ် ရှိတဲ့အတွက် နေရာပြည့်သွားရင် ဘယ် data တွေကို အရင်ဖျက်ထုတ်မလဲဆိုတာ (ဥပမာ - Least-recently-used) သတ်မှတ်ထားရပါမယ်။
*   **Consistency:** ဒီ pattern က data store နဲ့ cache ကြားမှာ data တွေ အမြဲတမ်း တစ်ထပ်တည်း ဖြစ်နေဖို့ 100% မအာမခံနိုင်ပါဘူး။ အပြင်ကနေ database ထဲက data ကို တိုက်ရိုက်ပြင်လိုက်ရင် cache ထဲမှာ ကျန်နေခဲ့နိုင်ပါတယ်။
*   **Priming the Cache:** Application စစချင်းမှာပဲ ခဏခဏ သုံးမယ့် data တွေကို cache ထဲ ကြိုထည့်ထားတာမျိုး (Prepopulation) လုပ်ထားရင် ပိုကောင်းပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Cache system က read-through သို့မဟုတ် write-through operation တွေကို ကိုယ်တိုင် မလုပ်ပေးနိုင်တဲ့အခါ။
*   Resource လိုအပ်ချက်က ခန့်မှန်းရ ခက်ခဲတဲ့အခါ (ဒီ pattern က လိုအပ်မှသာ load လုပ်တာဖြစ်လို့ အဆင်ပြေပါတယ်)။
*   Data တွေက ခဏခဏ ဖတ်ရပေမဲ့ ပြောင်းလဲမှု နည်းတဲ့အခါ။

### ဘယ်အချိန်မှာ မသုံးသင့်ဘူးလဲ?

*   Data တွေက အရမ်းကို sensitive ဖြစ်နေတဲ့အခါ (ဥပမာ - Security ဆိုင်ရာ data တွေ)။ ဒါမျိုးကို cache ထဲ ထည့်ထားတာက မသင့်တော်ပါဘူး။
*   Data တွေက static ဖြစ်နေပြီး cache ထဲမှာ အကုန်ဆံ့တယ်ဆိုရင်တော့ application စတက်ကတည်းက ကြိုတင်ထည့်ထားတာက ပိုကောင်းပါတယ်။
*   Request တော်တော်များများက cache ထဲမှာ မရှိနိုင်တဲ့ အခြေအနေမျိုး (Cache miss များလွန်းရင် cache ကို စစ်နေရတာက အချိန်ပိုကုန်စေပါတယ်)။

### Workload Design

Cache-Aside pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | Database မှာ ပြဿနာတစ်ခုခုတက်ရင်တောင် cache ထဲက data တွေကို သုံးနိုင်တဲ့အတွက် system ရဲ့ availability ကို တက်လာစေပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | Database ဆီ ခဏခဏသွားစရာမလိုဘဲ cache ကနေပဲ အမြန်ဖတ်နိုင်လို့ latency လျော့နည်းပြီး performance ပိုကောင်းစေပါတယ်။ |

### Example

အောက်က code ကတော့ [.NET](https://github.com/StackExchange/StackExchange.Redis) နဲ့ Redis ကို သုံးပြီး Cache-Aside pattern ကို ဘယ်လို implement လုပ်မလဲဆိုတာ ပြထားတာပါ။

**1. Data ဖတ်တဲ့အပိုင်း (GetMyEntityAsync)**
```csharp
public async Task<MyEntity> GetMyEntityAsync(int id)
{
  var key = $"MyEntity:{id}";
  var cache = Connection.GetDatabase();

  // Cache ထဲမှာ ရှိမရှိ အရင်ကြည့်တယ်
  var json = await cache.StringGetAsync(key).ConfigureAwait(false);
  var value = string.IsNullOrWhiteSpace(json)
                ? default(MyEntity)
                : JsonConvert.DeserializeObject<MyEntity>(json);

  if (value == null) // Cache Miss ဖြစ်သွားရင်
  {
    // မူရင်း Database ဆီကနေ သွားယူတယ်
    value = await GetFromDatabaseAsync(id);

    if (value != null)
    {
      // Cache ထဲ ပြန်ထည့်တယ် (ဥပမာ - ၅ မိနစ် သက်တမ်းထားတယ်)
      await cache.StringSetAsync(key, JsonConvert.SerializeObject(value)).ConfigureAwait(false);
      await cache.KeyExpireAsync(key, TimeSpan.FromMinutes(5));
    }
  }
  return value;
}
```

**2. Data ပြင်တဲ့အပိုင်း (UpdateEntityAsync)**
```csharp
public async Task UpdateEntityAsync(MyEntity entity)
{
    // Database ထဲမှာ အရင်ပြင်တယ်
    await this.store.UpdateEntityAsync(entity).ConfigureAwait(false);

    // ပြီးရင် Cache ထဲက data အဟောင်းကို ဖျက်ပစ်လိုက်တယ် (Invalidate)
    var cache = Connection.GetDatabase();
    var key = $"MyEntity:{entity.Id}";
    await cache.KeyDeleteAsync(key).ConfigureAwait(false);
}
```

အချုပ်ပြောရရင် Cache-Aside Pattern ဆိုတာ application ရဲ့ performance ကို တက်လာစေဖို့နဲ့ database ဆီက ဝန်ထုတ်ဝန်ပိုးတွေကို လျှော့ချပေးဖို့အတွက် အလွန်အသုံးဝင်တဲ့ နည်းဗျူဟာတစ်ခု ဖြစ်ပါတယ်။
