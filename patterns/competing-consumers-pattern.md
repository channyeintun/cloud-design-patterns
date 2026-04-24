# Competing Consumers Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ message queue ထဲက အလုပ်တွေကို မြန်မြန်ဆန်ဆန် ပြီးမြောက်အောင် consumer service instances အများကြီးသုံးပြီး ဝိုင်းဝန်းလုပ်ဆောင်ကြတဲ့ **Competing Consumers Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ဥပမာပေးရရင် "ဘဏ်တစ်ခုမှာ ငွေထုတ်ဖို့ စောင့်နေတဲ့သူတွေ (Messages) အများကြီး ရှိနေတဲ့အခါ ငွေကိုင်ကောင်တာ (Consumers) အများကြီး ဖွင့်ပြီး ဝိုင်းဝန်ဆောင်မှုပေးတဲ့" ပုံစံမျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Cloud applications တွေမှာ request တွေက အချိန်နဲ့အမျှ အတက်အကျ ရှိတတ်ပါတယ်။ တစ်ခါတလေမှာ user တွေ အရမ်းများလာတဲ့အခါ (Peak hours) request တွေက တစ်စက္ကန့်ကို ရာနဲ့ချီပြီး ရောက်လာနိုင်ပါတယ်။ အဲဒီအခါမှာ consumer instance တစ်ခုတည်းနဲ့တင် အကုန်လုံးကို မနိုင်မနင်း ဖြစ်လာနိုင်ပါတယ်။

အကယ်၍ request တွေက queue ထဲမှာ အရမ်းစုပုံလာရင်:
*   User တွေအတွက် အလုပ်ပြီးဖို့ စောင့်ရတဲ့အချိန်က အရမ်းကြာသွားပါမယ်။
*   Messaging system မှာ ဝန်ပိပြီး system တစ်ခုလုံး နှေးသွားနိုင်ပါတယ်။
*   Consumer instance သာ ပျက်သွားရင် အလုပ်တွေ အကုန်ရပ်တန့်သွားပါမယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် **Competing Consumers Pattern** ကို သုံးပါတယ်။ Message queue တစ်ခုတည်းကနေ message တွေကို ယူပြီး အလုပ်လုပ်မယ့် consumer instances အများကြီး (Pool of consumers) ကို ထားရှိလိုက်တာပါ။

![Diagram that shows how a message queue distributes work to service instances.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/competing-consumers-diagram.png)

ဒီလိုလုပ်ခြင်းအားဖြင့် -
*   **Throughput မြင့်မားခြင်း:** Consumer instances အများကြီးက ပြိုင်တူ (Parallel) အလုပ်လုပ်ကြတဲ့အတွက် အလုပ်တွေက ပိုပြီး မြန်မြန်ပြီးသွားပါတယ်။
*   **Scalability:** Queue ထဲမှာ message တွေ အရမ်းများလာရင် consumer instance တွေကို လိုအပ်သလို (Autoscaling သုံးပြီး) တိုးလိုက်၊ လျော့လိုက် လုပ်လို့ ရပါတယ်။
*   **High Availability:** Consumer instance တစ်ခု ပျက်သွားရင်တောင် ကျန်တဲ့ instance တွေက ဆက်ပြီး အလုပ်လုပ်ပေးနိုင်တဲ့အတွက် system က ရပ်မသွားပါဘူး။
*   **Load Balancing:** Messaging system က message တစ်ခုကို consumer တစ်ခုဆီပဲ ရောက်အောင် အလိုအလျောက် ခွဲဝေပေးတဲ့အတွက် ဝန်ကို မျှတအောင် လုပ်ပေးပြီးသား ဖြစ်သွားပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Message Ordering:** Consumer တွေက ပြိုင်တူ ယူလုပ်ကြတဲ့အတွက် message တွေက ရောက်လာတဲ့ အစီအစဉ်အတိုင်း ပြီးချင်မှ ပြီးပါမယ်။ အစီအစဉ်က အရေးကြီးရင်တော့ Service Bus ရဲ့ [Message Sessions](https://learn.microsoft.com/en-us/azure/service-bus-messaging/message-sessions) လိုမျိုး feature တွေကို သုံးဖို့ လိုအပ်ပါတယ်။
*   **Idempotency:** Instance တစ်ခု ပျက်သွားလို့ message ကို တခြား instance တစ်ခုက ပြန်ယူလုပ်တဲ့အခါ အလုပ်တွေ နှစ်ခါ ထပ်မဖြစ်သွားအောင် command တွေက **Idempotent** ဖြစ်ဖို့ အရမ်းအရေးကြီးပါတယ်။
*   **Poison Messages:** တချို့ message တွေက error ပါနေလို့ consumer တိုင်းက ယူလုပ်ပေမဲ့ အဆင်မပြေဘဲ queue ထဲ ခဏခဏ ပြန်ရောက်နေတတ်ပါတယ်။ ဒါမျိုးကို ကာကွယ်ဖို့ [Dead-letter queues](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-dead-letter-queues) သုံးပြီး သီးခြား ဖယ်ထုတ်ထားရပါမယ်။
*   **Result Handling:** Consumer က အလုပ်ပြီးလို့ ရလဒ်ကို frontend ဆီ ပြန်ပေးချင်ရင် တိုက်ရိုက်ပေးဖို့ ခက်ခဲနိုင်ပါတယ်။ ဒါကြောင့် response queue သီးခြားထားတာမျိုး သုံမဟုတ် database တစ်ခုခုမှာ သိမ်းထားတာမျိုး လုပ်ရပါမယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   အလုပ်တွေကို asynchronous (နောက်ကွယ်ကနေ) လုပ်လို့ရတဲ့အခါ။
*   အလုပ်တစ်ခုနဲ့တစ်ခုက သီးခြားလွတ်လပ်ပြီး ပြိုင်တူ လုပ်ဆောင်လို့ရတဲ့အခါ။
*   အလုပ်ပမာဏက ခန့်မှန်းရခက်ပြီး အတက်အကျ အရမ်းများတဲ့အခါ။

### ဘယ်အချိန်မှာ မသုံးသင့်ဘူးလဲ?

*   အလုပ်တွေကို တစ်ခုပြီးမှ တစ်ခု (Sequential) အစဉ်လိုက် လုပ်ရမှာဖြစ်ပြီး ပြိုင်တူလုပ်လို့ မရတဲ့အခါ။
*   အလုပ်က ချက်ချင်းပြီးမှဖြစ်မယ့် (Synchronous) အခြေအနေမျိုးတွေမှာ။

### Workload Design

Competing Consumers pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | Consumer instances တွေ အများကြီး ရှိနေတဲ့အတွက် တစ်ခုပျက်သွားရင်တောင် ကျန်တဲ့ instance တွေက ဆက်လက်လုပ်ဆောင်နိုင်လို့ system ရဲ့ availability ကို မြင့်တက်စေပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | အလုပ်တွေကို ပြိုင်တူ လုပ်ဆောင်နိုင်တဲ့အတွက် throughput ကို မြင့်တက်စေပြီး scaling လုပ်ရတာလည်း ပိုပြီး ထိရောက်ပါတယ်။ |

### Example

Azure မှာဆိုရင် [Azure Service Bus Queue](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-queues-topics-subscriptions) နဲ့ [Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-overview) တို့ကို တွဲသုံးပြီး ဒီ pattern ကို အလွယ်တကူ implement လုပ်နိုင်ပါတယ်။

![Diagram that uses Service Bus to distribute work to Functions.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/competing-consumers.svg)

Azure Functions က queue ထဲမှာ message တွေ များလာရင် instance တွေကို အလိုအလျောက် တိုးပေး (Scale out) ပါတယ်။ အဲဒီ instance တွေက queue ထဲက message တွေကို ဝိုင်းဝန်းပြီး pull လုပ်ကာ process လုပ်ပေးကြမှာ ဖြစ်ပါတယ်။

### Related Resources
*   [Asynchronous Request-Reply pattern](asynchronous-request-reply-pattern.md)
*   [Pipes and Filters pattern](pipes-and-filters-pattern.md)
*   [Priority Queue pattern](priority-queue-pattern.md)

အချုပ်ပြောရရင် Competing Consumers Pattern ဆိုတာ အလုပ်တွေကို "လက်စွမ်းပြပြီး တစ်ယောက်တည်း လုပ်မယ့်အစား ဝိုင်းဝန်းကူညီပြီး မြန်မြန်ပြီးအောင် လုပ်ဆောင်တဲ့" ထိရောက်တဲ့ cloud design ပုံစံတစ်ခု ဖြစ်ပါတယ်။
