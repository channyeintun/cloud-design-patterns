# Rate Limiting Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ application တစ်ခုကနေ တခြား service တစ်ခုကို requests တွေ ပို့တဲ့အခါ သတ်မှတ်ထားတဲ့ ပမာဏထက် မကျော်လွန်အောင် ထိန်းချုပ်ပေးတဲ့ **Rate Limiting Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ပြောရရင်တော့ "လမ်းတစ်ခုမှာ ကားတွေ အစုလိုက်အပြုံလိုက် တိုးမဝင်သွားအောင် မီးပွိုင့်ကနေ တစ်သုတ်ချင်းစီ ခွဲလွှတ်ပေးသလိုမျိုး" ပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Cloud services အများစုက [Throttling Pattern](throttling-pattern.md) ကို သုံးပြီး သူတို့ရဲ့ resources တွေကို ကာကွယ်ကြပါတယ်။ ဆိုလိုတာက ကိုယ်က requests တွေ အရမ်းမြန်မြန် ပို့မိရင် သူတို့က "တော်ပြီ၊ ခဏစောင့်ဦး" ဆိုပြီး error ပြန်လွှတ်ပါလိမ့်မယ်။

ဒီနေရာမှာ Rate Limiting မသုံးဘဲ Requests တွေကိုပဲ ထပ်ခါထပ်ခါ ပို့နေရင် (Naive retry) အောက်ပါ ပြဿနာတွေ ဖြစ်လာနိုင်ပါတယ် -
*   **Wasted Resources:** ပို့လိုက်သမျှ requests အများစုက အငြင်းခံရ (Rejected) တဲ့အတွက် network traffic နဲ့ CPU တွေ အလဟဿ ဖြစ်ကုန်ပါတယ်။
*   **Increased Latency:** ခဏခဏ retry လုပ်နေရတဲ့အတွက် အလုပ်တစ်ခု ပြီးဖို့ ကြာချိန် ပိုများသွားပါတယ်။
*   **Logging Overhead:** Error တွေ အများကြီးတက်လာတဲ့အတွက် log တွေ အရမ်းများလာပြီး အဲဒါတွေကို ပြန်စစ်ရတာ ဝန်ပိစေပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် Requests တွေကို သတ်မှတ်ထားတဲ့ နှုန်းထား (Rate) အတိုင်းပဲ စနစ်တကျ လွှတ်ပေးရပါမယ်။

![A durable messaging flow with three job processors calling into a throttled service.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/rate-limiting-pattern-01.png)

အဓိက နည်းဗျူဟာတွေကတော့ -
1.  **Durable Messaging:** Requests တွေကို တိုက်ရိုက်မပို့ဘဲ Azure Event Hubs သို့မဟုတ် Service Bus လိုမျိုး နေရာမှာ အရင်စုထားလိုက်ပါတယ်။
2.  **Controlled Dequeuing:** Job processor တွေက queue ထဲကနေ data ကို ဆွဲထုတ်တဲ့အခါ backend service က ခံနိုင်တဲ့ နှုန်းထားအတိုင်းပဲ (ဥပမာ - ၁ စက္ကန့်ကို ၂၀) ဆွဲထုတ်ပြီး ပို့ပါတယ်။
3.  **Granular Release:** အလုပ်တွေကို တစ်စက္ကန့်မှာ တစ်ခါတည်း အပုံလိုက် လွှတ်မယ့်အစား၊ အဲဒီတစ်စက္ကန့်ကိုပဲ စိတ်ပိုင်းပြီး (ဥပမာ - ၂၀၀ မီလီစက္ကန့်တိုင်း ၅ ခုစီ) ဖြန့်လွှတ်ပေးခြင်းအားဖြင့် traffic ကို ပိုမို ငြိမ်သက်စေပါတယ်။

![A chart showing rate limiting over time.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/rate-limiting-pattern-02.png)

### Distributed Rate Limiting (Uncoordinated Processes)

အကယ်၍ system က နေရာအနှံ့မှာ ပြန့်နေပြီး (Distributed)၊ အချင်းချင်း မသိတဲ့ processes တွေက service တစ်ခုတည်းကို ပြိုင်တူ သုံးနေရရင် ဘယ်လိုလုပ်မလဲ?
ဒါကို ဖြေရှင်းဖို့ **Partitioning** နဲ့ **Distributed Mutex** ကို သုံးနိုင်ပါတယ်။ Service ရဲ့ capacity ကို အပိုင်းလေးတွေ ခွဲလိုက်ပြီး (ဥပမာ - ၅ ပိုင်း)၊ process တစ်ခုချင်းစီက သတ်မှတ်ထားတဲ့ အချိန်တစ်ခုအတွက် အဲဒီ capacity တစ်ခုပေါ်မှာ "သော့ခတ် (Lease)" ယူရပါမယ်။ သော့ရတဲ့သူပဲ အဲဒီ capacity ကို သုံးခွင့်ရှိမှာပါ။

![Azure Blob partitions](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/rate-limiting-pattern-03.png)

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Handle Throttling Errors:** Rate limiting လုပ်ထားပေမဲ့လည်း တခြား application တွေကြောင့် service က throttle ဖြစ်နိုင်ပါသေးတယ်။ ဒါကြောင့် error တက်လာရင် စနစ်တကျ ကိုင်တွယ်ဖို့ လိုနေပါသေးတယ်။
*   **Coordinate Workstreams:** Database တစ်ခုတည်းကို bulk insert ရော၊ query ရော လုပ်နေရင် အဲဒီအလုပ် ၂ ခုစလုံးကို rate limiting strategy ထဲမှာ ပေါင်းထည့် စဉ်းစားရပါမယ်။
*   **Memory Consumption:** Data တွေကို queue ထဲမှာ စုထားတဲ့အတွက် queue ရဲ့ storage capacity ကိုလည်း သတိထားရပါမယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Throttling limits ရှိတဲ့ service တွေကို သုံးစွဲတဲ့အခါ။
*   Batch processing လိုမျိုး အလုပ်အများကြီးကို တစ်ပြိုင်တည်း လုပ်ရတဲ့အခါ။
*   Network traffic ကို ငြိမ်သက်အောင် ထိန်းချုပ်ချင်တဲ့အခါ။

### Workload Design

Rate Limiting pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | Service ရဲ့ ကန့်သတ်ချက်တွေကို လိုက်နာပေးခြင်းအားဖြင့် system တစ်ခုလုံး ပျက်မသွားအောင် (Self-preservation) ကာကွယ်ပေးပါတယ်။ |

### Difference from Queue-Based Load Leveling

ဒီ pattern ၂ ခုက ဆင်ပေမဲ့ ကွာခြားချက် ရှိပါတယ် -
*   **Load Leveling:** အဓိကအားဖြင့် load မငြိမ်တာကို buffer ခံပေးတာပါ။
*   **Rate Limiting:** Backend ရဲ့ တိကျတဲ့ throttling limit ကို သိပြီး အဲဒါထက် မကျော်အောင် စနစ်တကျ တွက်ချက် ထိန်းချုပ်တာပါ။ Distributed စနစ်တွေမှာ capacity ခွဲဝေဖို့အတွက် ပိုပြီး သင့်တော်ပါတယ်။

### Related Resources
*   [Throttling pattern](throttling-pattern.md)
*   [Retry pattern](retry-pattern.md)
*   [Queue-Based Load Leveling pattern](queue-based-load-leveling-pattern.md)

အချုပ်ပြောရရင် Rate Limiting Pattern ဆိုတာ cloud application တွေမှာ resources တွေကို အထိရောက်ဆုံး သုံးစွဲပြီး၊ ဝန်ဆောင်မှုတွေနဲ့ အဆင်ပြေပြေ ချိတ်ဆက်နိုင်အောင် ကူညီပေးတဲ့ အလွန်အသုံးဝင်တဲ့ နည်းဗျူဟာတစ်ခု ဖြစ်ပါတယ်။
