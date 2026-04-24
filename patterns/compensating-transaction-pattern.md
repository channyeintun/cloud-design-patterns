# Compensating Transaction Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ distributed system တွေမှာ အလုပ်တစ်ခုခုလုပ်ရင်း အလယ်အလတ်အဆင့်မှာ မှားသွားခဲ့ရင် အရင်လုပ်ခဲ့ပြီးသား အဆင့်တွေကို ပြန်ပြီး ပြုပြင်ပေးတဲ့ (Undo လုပ်ပေးတဲ့) **Compensating Transaction Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ပြောရရင်တော့ "တစ်ခုခု မှားသွားရင် အရင်လုပ်ထားတာတွေကို အဆင်ပြေအောင် ပြန်လိုက်ရှင်းပေးတဲ့" ပုံစံမျိုးပါ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Cloud applications တွေမှာ အလုပ်တစ်ခုတည်းကတင် service ပေါင်းစုံ၊ database ပေါင်းစုံမှာ သွားပြီး အလုပ်လုပ်ရတာမျိုး ရှိပါတယ်။ ဥပမာ - ခရီးသွား website တစ်ခုမှာ လေယာဉ်လက်မှတ်ဖြတ်မယ်၊ ဟိုတယ်ဘိုကင်တင်မယ်၊ ကားငှားမယ် ဆိုပါစို့။

Distributed system မှာ အစဉ်အလာအရ သုံးခဲ့တဲ့ ACID transactions (အကုန်လုံး အောင်မြင်မှ သိမ်းမယ်၊ တစ်ခုမှားရင် အကုန်ပြန်ဖျက်မယ်) ဆိုတာမျိုးက လုပ်ရခက်ပါတယ်။ ဘာလို့လဲဆိုတော့ service တစ်ခုချင်းစီက သီးခြားစီ ဖြစ်နေလို့ပါ။ ဒါကြောင့် ကျွန်တော်တို့က **Eventual Consistency** (နောက်ဆုံးမှာတော့ အကုန်လုံး အဆင်ပြေသွားလိမ့်မယ်) ဆိုတဲ့ ပုံစံကို သုံးကြပါတယ်။

ဒါပေမဲ့ ပြဿနာက - လေယာဉ်လက်မှတ်လည်း ဝယ်ပြီးပြီ၊ ဒါပေမဲ့ ဟိုတယ်ဘိုကင် တင်တဲ့အခါမှာ အခန်းမရှိလို့ မှားသွားတယ် ဆိုပါစို့။ အဲဒီအခါမှာ ဝယ်ပြီးသား လေယာဉ်လက်မှတ်ကို ဘယ်လိုပြန်လုပ်မလဲ? Database မှာ rollback လုပ်သလိုမျိုး ရိုးရိုးလေး ပြန်ဖျက်လို့ မရပါဘူး။ ဘာလို့လဲဆိုတော့ လေယာဉ်လက်မှတ်က ဝယ်ပြီးသွားပြီဖြစ်လို့ လေယာဉ်ကုမ္ပဏီဆီမှာ cancellation process တွေ လုပ်ရမှာ ဖြစ်လို့ပါ။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် **Compensating Transaction** ကို သုံးပါတယ်။ အလုပ်တစ်ခုကို လုပ်ဆောင်တဲ့အခါ အဆင့်တိုင်းမှာ "အကယ်၍ မှားသွားရင် ဘယ်လိုပြန်ပြင်မလဲ" ဆိုတဲ့ အစီအစဉ်ပါ တစ်ပါတည်း မှတ်ထားရပါမယ်။

![Diagram that shows the steps to create an itinerary and the steps of the compensating transaction that cancel the itinerary.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/compensating-transaction.svg)

အပေါ်က ပုံမှာဆိုရင် -
1.  လေယာဉ်လက်မှတ် ဘိုကင်တင်တယ် (Book flight) -> မှားသွားရင် ပြန်ဖျက်မယ် (Cancel flight)။
2.  ကားငှားတယ် (Book car) -> မှားသွားရင် ပြန်ဖျက်မယ် (Cancel car)။
3.  ဟိုတယ်ဘိုကင်တင်တယ် (Book hotel) -> မှားသွားရင် ပြန်ဖျက်မယ် (Cancel hotel)။

အကယ်၍ ဟိုတယ်ဘိုကင် တင်တဲ့အခါမှာ မှားသွားရင် system က အရင်အောင်မြင်ခဲ့တဲ့ ကားငှားတာနဲ့ လေယာဉ်လက်မှတ် ဘိုကင်တင်တာတွေကို အလိုအလျောက် ပြန်လိုက်ဖျက် (Compensate လုပ်) ပေးမှာ ဖြစ်ပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Idempotency:** Compensating action တွေဟာ အကြောင်းအမျိုးမျိုးကြောင့် ထပ်ခါတလဲလဲ run ရနိုင်ပါတယ်။ ဒါကြောင့် command တွေဟာ idempotency (ဘယ်နှစ်ခါပဲ run run ရလဒ်မပြောင်းလဲတာ) ဖြစ်ဖို့ လိုအပ်ပါတယ်။
*   **Business Rules:** ပြန်ဖျက်တဲ့အခါမှာ ရိုးရိုး rollback လုပ်တာထက် ပိုရှုပ်ထွေးနိုင်ပါတယ်။ ဥပမာ - လေယာဉ်လက်မှတ် ပြန်ဖျက်ရင် refund အပြည့်မရတာမျိုး သို့မဟုတ် cancellation fee ပေးရတာမျိုး စတဲ့ business logic တွေကို ထည့်သွင်းစဉ်းစားရပါမယ်။
*   **Manual Intervention:** တချို့ အခြေအနေတွေမှာ system က အလိုအလျောက် ပြန်မပြင်ပေးနိုင်တာမျိုး ရှိနိုင်ပါတယ်။ အဲဒီအခါမှာတော့ Admin သို့မဟုတ် လူကိုယ်တိုင် ဝင်ရောက် ဖြေရှင်းဖို့အတွက် alert ပေးတဲ့ စနစ် လိုအပ်ပါတယ်။
*   **Retry First:** အလုပ်တစ်ခု မှားသွားရင် ချက်ချင်း ပြန်မဖျက်သေးဘဲ ခဏတာ ဖြစ်တတ်တဲ့ error ဆိုရင် [Retry Pattern](retry-pattern.md) ကို သုံးပြီး အရင်ကြိုးစားကြည့်သင့်ပါတယ်။ အကြိမ်ကြိမ် ကြိုးစားလို့မှ မရတော့မှသာ compensation ကို စတင်သင့်ပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   အလုပ်တစ်ခုက အဆင့်ပေါင်းစုံ၊ service ပေါင်းစုံမှာ ပြန့်နှံ့နေပြီး တစ်ခုခုမှားရင် အရင်အဆင့်တွေကို ပြန်ပြင်ဖို့ လိုအပ်တဲ့အခါ။
*   Long-running workflows တွေမှာ အလုပ်လုပ်နေတဲ့အခါ။

### ဘယ်အချိန်မှာ မသုံးသင့်ဘူးလဲ?

*   အလုပ်တွေအားလုံးကို database တစ်ခုတည်းမှာပဲ acid transaction နဲ့ လုပ်လို့ရနေတဲ့အခါ။
*   Error ဖြစ်တာက ခဏတာဖြစ်ပြီး retry လုပ်ရုံနဲ့ ပြန်ကောင်းနိုင်တဲ့ အခြေအနေမျိုးတွေမှာ။

### Workload Design

Compensating Transaction pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | Distributed system တွေမှာ eventual consistency ကို အသုံးပြုတဲ့အခါ အမှားအယွင်းတွေကို ပြန်လည်ပြင်ဆင်နိုင်အောင် လုပ်ဆောင်ပေးတဲ့အတွက် system ရဲ့ reliability ကို တိုးတက်စေပါတယ်။ |

### Example

Azure မှာဆိုရင် [Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/overview) ကနေ orchestrator အနေနဲ့ အလုပ်လုပ်ပြီး [Azure Service Bus](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-messaging-overview) ကနေတစ်ဆင့် service တွေကို command တွေ ပို့ပေးနိုင်ပါတယ်။ အလုပ်တစ်ခုချင်းစီရဲ့ အခြေအနေကိုတော့ [Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/introduction) မှာ သိမ်းဆည်းထားပြီး မှားယွင်းမှု ဖြစ်လာတဲ့အခါမှာ အဲဒီ metadata တွေကို ကြည့်ပြီး ပြန်လည် ပြုပြင်ပေးမှာ ဖြစ်ပါတယ်။

![Diagram that shows an Azure implementation of the Compensating Transaction pattern.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/compensating-transaction-azure.svg)

### Related Resources
*   [Data Consistency Primer](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/dn589800(v=pandp.10))
*   [Saga pattern](saga-pattern.md)
*   [Scheduler Agent Supervisor pattern](scheduler-agent-supervisor-pattern.md)

အချုပ်ပြောရရင် Compensating Transaction Pattern ဆိုတာ distributed system တွေမှာ အမှားအယွင်းတွေကို စနစ်တကျနဲ့ စိတ်ချလက်ချ ပြန်လည် ကိုင်တွယ်ဖြေရှင်းနိုင်ဖို့အတွက် အလွန်အသုံးဝင်တဲ့ pattern တစ်ခု ဖြစ်ပါတယ်။
