# Messaging Bridge Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ မတူညီတဲ့ messaging စနစ်တွေ (ဥပမာ - RabbitMQ နဲ့ Azure Service Bus) ကို အသုံးပြုနေတဲ့ system တွေကို code တွေအများကြီး လိုက်ပြင်စရာမလိုဘဲ အချင်းချင်း ချိတ်ဆက်ပေးနိုင်တဲ့ **Messaging Bridge Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ပြောရရင်တော့ "ဘာသာစကား မတူတဲ့သူ ၂ ယောက်ကြားမှာ စကားပြန် (Bridge) တစ်ယောက် ခံပြီး အပြန်အလှန် စကားပြောခိုင်းတာ" မျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

ကုမ္ပဏီတစ်ခုမှာ system အဟောင်း (Legacy) က MSMQ ကို သုံးနေပြီး၊ system အသစ်က Cloud ပေါ်မှာ Azure Service Bus ကို သုံးနေတာမျိုး ရှိတတ်ပါတယ်။ ဒီ ၂ ခုကို ချိတ်ဆက်ချင်တဲ့အခါ -
*   **Code Changes:** System တစ်ခုချင်းစီမှာ messaging protocol တွေ လိုက်ပြင်ဖို့က ခက်ခဲပါတယ်။ အထူးသဖြင့် legacy system တွေကို ပြင်ဖို့က ပိုခက်ပါတယ်။
*   **Security & Availability:** HTTP web services တွေနဲ့ ချိတ်ရင်လည်း retry mechanism တွေ၊ security တွေကို ကိုယ်တိုင်လိုက်ဆောက်နေရလို့ ရှုပ်ထွေးပါတယ်။
*   **Integration Overhead:** System အသစ်တစ်ခု တိုးလာတိုင်း အဟောင်းတွေကို လိုက်ပြင်နေရတာက စရိတ်များစေပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် messaging infrastructure ၂ ခုကြားမှာ **Bridge** ဆိုတဲ့ component တစ်ခု ခံလိုက်တာပါ။ Bridge ရဲ့ အလုပ်က -
1.  Messaging system A (ဥပမာ - MSMQ) ကနေ message တွေကို ဆွဲယူ (Pull) မယ်။
2.  အဲဒီ message တွေကို messaging system B (ဥပမာ - Service Bus) ဆီကို ပြန်ပို့ (Push) ပေးမယ်။
3.  ဒီလိုလုပ်တဲ့အခါ message ထဲက အချက်အလက် (Payload) ကို ဘာမှ ပြောင်းလဲစရာ မလိုပါဘူး။

[![Diagram of the Messaging Bridge integrating MSMQ and Service Bus.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/messaging-bridge.png)](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/messaging-bridge.png#lightbox)

### Advantages (အားသာချက်များ)

*   **Minimal Modification:** ချိတ်ဆက်မယ့် system တွေက code တွေကို ပြင်စရာ မလိုသလောက် နည်းပါးပါတယ်။ သူတို့ကတော့ သူတို့ သုံးနေကျ queue ထဲကိုပဲ message ပို့လိုက်ရုံပါပဲ။
*   **Reliability:** HTTP ထက် ပိုပြီး စိတ်ချရပါတယ်။ Messaging စနစ်တွေမှာပါတဲ့ "At-least-once delivery" ကြောင့် message တွေ ပျောက်မသွားအောင် bridge က တာဝန်ယူပေးနိုင်ပါတယ်။
*   **Flexible Migration:** System တစ်ခုလုံးကို Cloud ပေါ် တစ်ခါတည်း အကုန်မရွှေ့နိုင်ရင်တောင် တဖြည်းဖြည်းချင်း တစ်ခုချင်းစီ ခွဲရွှေ့ဖို့ (Incremental migration) လွယ်ကူစေပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Message Size Limits:** မတူညီတဲ့ messaging စနစ်တွေမှာ message size သတ်မှတ်ချက် မတူတာကို သတိထားရပါမယ်။ (ဥပမာ - MSMQ မှာ 4MB ရပေမဲ့၊ တခြားနေရာမှာ 64KB ပဲ ရတာမျိုး ဖြစ်နိုင်ပါတယ်။)
*   **Deduplication:** တစ်ခါတလေ message တွေ နှစ်ခါရောက်လာနိုင်တဲ့အတွက် (Duplicates)၊ bridge မှာ သို့မဟုတ် receiver မှာ duplicate စစ်တဲ့ စနစ် ရှိဖို့ လိုပါတယ်။
*   **Poison Messages:** Message တစ်ခုက error တက်နေပြီး bridge က ခဏခဏ ပြန်ပို့နေရင် system တစ်ခုလုံး ရပ်မသွားအောင် circuit breaker သို့မဟုတ် dead-letter queue စနစ်တွေ သုံးရပါမယ်။
*   **Transactions:** System တွေကြားမှာ atomic transaction (အလုပ်အကုန်လုံး ပြီးမှ အောင်မြင်မယ်ဆိုတာမျိုး) ကို bridge ကနေ လုပ်ဖို့ ခက်ခဲပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   System အဟောင်းနဲ့ အသစ်ကို code မပြင်ဘဲ ချိတ်ဆက်ချင်တဲ့အခါ။
*   On-premises system ကို cloud component တွေနဲ့ ချိတ်ဆက်ချင်တဲ့အခါ။
*   Internet မငြိမ်တဲ့ နေရာတွေမှာရှိတဲ့ system တွေကို message တွေနဲ့ပဲ ချိတ်ထားချင်တဲ့အခါ။
*   Messaging စနစ်တစ်ခုကနေ နောက်တစ်ခုဆီကို တဖြည်းဖြည်းချင်း ပြောင်းရွှေ့ချင်တဲ့အခါ။

### Workload Design

Messaging Bridge pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Cost Optimization](https://learn.microsoft.com/en-us/azure/well-architected/cost-optimization/checklist) | System အဟောင်းတွေကို အကုန်အသစ်ပြန်မရေးရတော့တဲ့အတွက် ကုန်ကျစရိတ်ကို သက်သာစေပြီး system သက်တမ်းကို ပိုရှည်စေပါတယ်။ |
| [Operational Excellence](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/checklist) | System တွေကြားမှာ decoupling ဖြစ်စေတဲ့အတွက် တစ်ခုခုကို deployment လုပ်ရင် ကျန်တဲ့အပိုင်းတွေကို ထိခိုက်မှု နည်းပါးစေပါတယ်။ |

### Related Resources
*   [Competing Consumers pattern](competing-consumers-pattern.md)
*   [Retry pattern](retry-pattern.md)
*   [Circuit Breaker pattern](circuit-breaker-pattern.md)

အချုပ်ပြောရရင် Messaging Bridge Pattern ဆိုတာ မတူညီတဲ့ နည်းပညာတွေကြားမှာ ချောမွေ့စွာ ချိတ်ဆက်ပေးနိုင်တဲ့ "တံတား" တစ်ခု ဖြစ်ပြီး၊ system တွေကို အသစ်ပြန်မရေးဘဲ ခေတ်မီ Cloud နည်းပညာတွေနဲ့ တွဲဖက် အသုံးပြုနိုင်အောင် ကူညီပေးပါတယ်။
