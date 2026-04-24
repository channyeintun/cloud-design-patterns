# Pipes and Filters Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ ရှုပ်ထွေးတဲ့ အလုပ်တစ်ခုကို သီးခြားလွတ်လပ်တဲ့ အဆင့်လေးတွေ (Filters) အဖြစ် ခွဲထုတ်လိုက်ပြီး၊ အဲဒီအဆင့်တွေကို ပိုက်လိုင်း (Pipes) တွေနဲ့ ချိတ်ဆက်လိုက်တဲ့ **Pipes and Filters Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ဥပမာပေးရရင် "ရေသန့်စက်တစ်ခုမှာ ရေကို အဆင့်ဆင့် စစ်ထုတ်သလိုမျိုး၊ အဆင့်တိုင်းက သူ့အလုပ်သူလုပ်ပြီး နောက်တစ်ဆင့်ကို လက်ဆင့်ကမ်းပေးလိုက်တာ" မျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Application တစ်ခုမှာ အလုပ်တစ်ခုပြီးဖို့ အဆင့်ပေါင်းစုံ လုပ်ရလေ့ရှိပါတယ်။ ဥပမာ - ပုံတစ်ပုံကို upload လုပ်တဲ့အခါ format စစ်မယ်၊ size လျှော့မယ်၊ watermark ထည့်မယ်၊ ပြီးမှ cloud မှာ သိမ်းမယ်။ ဒါတွေကို code တစ်နေရာတည်းမှာ အကုန်စုရေးထားရင် (Monolithic approach) -
*   **Hard to Reuse:** Watermark ထည့်တဲ့ code ကို တခြားနေရာမှာ ပြန်သုံးချင်ရင် ခက်ခဲပါတယ်။
*   **Scaling Issues:** Size လျှော့တဲ့အဆင့်က CPU အရမ်းသုံးရင် application တစ်ခုလုံးကို scale လုပ်ရပါတော့မယ်။ အဲဒီအဆင့်လေးတစ်ခုတည်းကိုပဲ သီးခြား scale လုပ်လို့ မရပါဘူး။
*   **Inflexible:** အဆင့်တွေကို ရှေ့နောက်ပြောင်းချင်ရင် သို့မဟုတ် အဆင့်သစ်တစ်ခု ထည့်ချင်ရင် code တစ်ခုလုံးကို လိုက်ပြင်ပြီး ပြန်စစ်နေရပါတယ်။

![Diagram that shows a solution implemented with monolithic modules.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/pipes-and-filters-modules.png)

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် အဆင့်တစ်ခုချင်းစီကို သီးခြားလွတ်လပ်တဲ့ **Filter** တွေအဖြစ် ခွဲထုတ်လိုက်တာပါ။ Filter တစ်ခုချင်းစီက သူ့အလုပ်သူပဲ သိပါတယ်။ Filter တွေကို ချိတ်ဆက်ပေးတဲ့ လမ်းကြောင်းကိုတော့ **Pipe** လို့ ခေါ်ပါတယ်။

![Diagram that shows a solution implemented with pipes and filters.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/pipes-and-filters-solution.png)

Filter တွေရဲ့ အားသာချက်ကတော့ -
*   **Reusability:** Filter တစ်ခုကို တခြား pipeline တွေမှာလည်း ပြန်သုံးနိုင်ပါတယ်။
*   **Independent Scaling:** CPU သုံးတဲ့ filter ကိုပဲ powerful ဖြစ်တဲ့ hardware မှာ run ပြီး အများကြီး scale လုပ်ထားနိုင်ပါတယ်။
*   **Loose Coupling:** Filter တွေက အချင်းချင်း မသိကြပါဘူး။ သူတို့က input နဲ့ output format ကိုပဲ သိကြတာပါ။

### Independent Scaling and Parallelism

Filter တစ်ခုချင်းစီကို သီးခြားစီ scale လုပ်နိုင်တဲ့အတွက် performance အရမ်းကောင်းပါတယ်။ ဥပမာ - Filter 2 က နှေးနေရင် သူ့ကို instance ၃ ခုလောက် ခွဲပြီး run ခိုင်းထားနိုင်ပါတယ်။

![Diagram that shows an example applied to the pipeline for the data from Source 1.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/pipes-and-filters-load-balancing.png)

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Complexity:** Filter တွေအများကြီးကို နေရာအနှံ့မှာ ခွဲပြီး run ထားရင် ဒါတွေကို စီမံခန့်ခွဲရတာ ရှုပ်ထွေးနိုင်ပါတယ်။
*   **Reliability:** Pipe တွေ (ဥပမာ - Queues) ထဲမှာ data တွေ ပျောက်မသွားအောင် သေချာလုပ်ထားရပါမယ်။
*   **Idempotency:** Filter တစ်ခုက အလုပ်လုပ်နေတုန်း ပျက်သွားရင်၊ နောက်တစ်ကြိမ် ပြန်လုပ်တဲ့အခါ data တွေ ထပ်မနေအောင် (Idempotent ဖြစ်အောင်) ရေးထားဖို့ လိုပါတယ်။
*   **State & Context:** Filter တွေက stateless (အမှတ်အသား မရှိတာ) ဖြစ်သင့်ပါတယ်။ ဒါပေမဲ့ အလုပ်လုပ်ဖို့အတွက် context (Data) တွေအများကြီး လိုအပ်နေရင် performance ကို ထိခိုက်နိုင်ပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   အလုပ်တစ်ခုကို အဆင့်ဆင့် ခွဲခြားလို့ လွယ်ကူတဲ့အခါ။
*   အဆင့်တစ်ခုချင်းစီမှာ မတူညီတဲ့ scaling လိုအပ်ချက်တွေ ရှိတဲ့အခါ။
*   အဆင့်တွေကို လွတ်လပ်စွာ ရှေ့နောက်ပြောင်းလဲချင်တဲ့အခါ။

### Workload Design

Pipes and Filters pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | အလုပ်တစ်ခုချင်းစီကို သီးခြားစီ ခွဲထုတ်လိုက်တဲ့အတွက် logic တွေကို ပိုမိုရိုးရှင်းစေပြီး စစ်ဆေးရလွယ်ကူစေပါတယ်။ |

### Example (Image Processing)

ပုံတွေကို upload တင်တဲ့ system တစ်ခုမှာ Azure Functions တွေကို သုံးပြီး filter တစ်ခုချင်းစီ (Resize, Watermark, CDN Publish) ကို implement လုပ်နိုင်ပါတယ်။ အဆင့်တစ်ခုနဲ့တစ်ခုကြားမှာ Azure Queue Storage ကို pipe အနေနဲ့ သုံးနိုင်ပါတယ်။

```csharp
[Function(nameof(ResizeFilter))]
[QueueOutput("next-pipe")]
public async Task<string> RunAsync(
  [QueueTrigger("current-pipe")] string imagePath)
{
    // ပုံကို size လျှော့တဲ့ logic ရေးမယ်
    return imagePath; // နောက်တစ်ဆင့်ကို လက်ဆင့်ကမ်းမယ်
}
```

### Related Resources
*   [Claim-Check pattern](claim-check-pattern.md)
*   [Competing Consumers pattern](competing-consumers-pattern.md)
*   [Compensating Transaction pattern](compensating-transaction-pattern.md)

အချုပ်ပြောရရင် Pipes and Filters Pattern ဆိုတာ ရှုပ်ထွေးတဲ့ လုပ်ငန်းစဉ်တွေကို အပိုင်းပိုင်းခွဲပြီး စနစ်တကျနဲ့ စွမ်းဆောင်ရည်မြင့်မားစွာ လုပ်ဆောင်နိုင်အောင် ကူညီပေးတဲ့ အလွန်အသုံးဝင်တဲ့ architecture တစ်ခု ဖြစ်ပါတယ်။
