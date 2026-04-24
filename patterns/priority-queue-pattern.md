# Priority Queue Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ အရေးကြီးတဲ့ အလုပ်တွေကို အရင်ဆုံး ဦးစားပေးပြီး လုပ်ဆောင်ပေးတဲ့ **Priority Queue Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ဥပမာပေးရရင် "ဆေးရုံတစ်ခုမှာ လူနာတွေကို ရောက်လာတဲ့ အစီအစဉ်အတိုင်း မကြည့်ဘဲ၊ အရေးပေါ်လူနာ (High Priority) ကို အရင်ကြည့်ပေးပြီး၊ ရိုးရိုးဖျားနာတဲ့သူ (Low Priority) ကိုတော့ ခဏစောင့်ခိုင်းထားတာ" မျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

ပုံမှန်အားဖြင့် queue တွေက FIFO (First-In, First-Out) စနစ်နဲ့ အလုပ်လုပ်ပါတယ်။ ဆိုလိုတာက အရင်ရောက်တဲ့သူက အရင်အလုပ်လုပ်ရတာပါ။ ဒါပေမဲ့ တကယ့် လက်တွေ့မှာ အလုပ်တိုင်းက အရေးကြီးပုံချင်း မတူကြပါဘူး -
*   **Varying Urgency:** တချို့ အလုပ်တွေက ချက်ချင်း ပြီးဖို့လိုပြီး၊ တချို့ကတော့ နောက်မှ ပြီးလည်း ရပါတယ်။
*   **SLA Requirements:** ပိုက်ဆံပိုပေးထားတဲ့ (Premium) customer တွေရဲ့ requests တွေကို ပိုမြန်မြန် ဖြေရှင်းပေးဖို့ လိုအပ်ပါတယ်။
*   **User Experience:** User ရဲ့ application သုံးနေတဲ့ အချိန်မှာ တိုက်ရိုက်သက်ရောက်မှုရှိတဲ့ အလုပ်တွေကို အရင်လုပ်ပေးသင့်ပါတယ်။

FIFO queue တစ်ခုတည်းမှာပဲ အကုန်စုထည့်ထားရင် အရေးကြီးတဲ့ အလုပ်တွေက အရေးမကြီးတဲ့ အလုပ်တွေရဲ့ နောက်မှာ ပိတ်မိနေနိုင်ပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် အလုပ်တစ်ခုချင်းစီမှာ **Priority** (ဦးစားပေး အဆင့်) သတ်မှတ်လိုက်တာပါ။ Priority မြင့်တဲ့ အလုပ်တွေကို အနိမ့်တွေထက် အရင်ဆုံး ဆွဲထုတ်ပြီး လုပ်ဆောင်ပေးမှာ ဖြစ်ပါတယ်။

ဒါကို နည်းလမ်း ၂ မျိုးနဲ့ implement လုပ်နိုင်ပါတယ် -

#### ၁။ Single Queue (Queue တစ်ခုတည်း သုံးခြင်း)
အလုပ်အားလုံးကို queue တစ်ခုတည်းထဲ ပို့မယ်၊ ဒါပေမဲ့ queue စနစ်ကိုယ်တိုင်က priority အလိုက် စီပေးထားတာပါ။ Consumer က အမြဲတမ်း priority အမြင့်ဆုံးကိုပဲ အရင်ယူပါတယ်။

![Diagram that illustrates a queuing mechanism that supports message prioritization.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/priority-queue-single-queue-single-pool.svg)

#### ၂။ Multiple Queues (Queue အများကြီး သုံးခြင်း)
Priority တစ်ခုချင်းစီအတွက် queue သီးခြားစီ ထားရှိတာပါ။ ဥပမာ - High Priority Queue နဲ့ Low Priority Queue ဆိုပြီး ၂ ခု ခွဲထားမယ်။ Consumer pool က High Priority Queue ထဲမှာ အလုပ်ရှိနေသရွေ့ အဲဒါကိုပဲ အရင်လုပ်မယ်၊ အဲဒီမှာ အလုပ်ကုန်ပြီဆိုမှ Low Priority Queue ကို သွားကြည့်မယ်။

![Diagram that illustrates the use of separate message queues for each priority.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/priority-queue-multiple-queues-multiple-pools.svg)

### Recommendations (အကြံပြုချက်များ)

*   **Define Priorities Clearly:** ဦးစားပေးအဆင့်တွေကို သေချာ သတ်မှတ်ပါ။ ဥပမာ - "High Priority ဆိုရင် ၁၀ စက္ကန့်အတွင်း ပြီးရမယ်" စသဖြင့်ပေါ့။
*   **Aged Message Priority:** Low priority အလုပ်တွေက အရမ်းကြာနေပြီဆိုရင် သူ့ရဲ့ priority ကို အလိုအလျောက် မြှင့်ပေးတဲ့ စနစ် ထည့်ထားသင့်ပါတယ်။ မဟုတ်ရင် အဲဒီအလုပ်တွေက ဘယ်တော့မှ ပြီးမှာ မဟုတ်တော့ပါဘူး။
*   **Scale Dynamically:** High priority queue မှာ အလုပ်တွေ အရမ်းများလာရင် consumer တွေကို အလိုအလျောက် တိုးပေး (Scale out) လုပ်ရပါမယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Queue Costs:** Queue တွေ အများကြီး သုံးရင် configuration စရိတ်နဲ့ monitoring လုပ်ရတာ ပိုရှုပ်ထွေးနိုင်ပါတယ်။
*   **Starvation:** High priority အလုပ်တွေပဲ အမြဲတမ်း ရောက်နေရင် low priority အလုပ်တွေက လုံးဝ အလုပ်မလုပ်ရတော့တာမျိုး (Starvation) ဖြစ်နိုင်ပါတယ်။
*   **Complexity:** Consumer တွေက queue အများကြီးကို စောင့်ကြည့်နေရတဲ့အတွက် logic ပိုရှုပ်ထွေးနိုင်ပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   အလုပ်တွေရဲ့ အရေးကြီးပုံ မတူညီတဲ့အခါ။
*   Customer အမျိုးအစားအလိုက် မတူညီတဲ့ service levels တွေ ပေးချင်တဲ့အခါ။
*   အရေးပေါ် အလုပ်တွေကို ချက်ချင်း လုပ်ဆောင်ပေးဖို့ လိုအပ်တဲ့အခါ။

### Workload Design

Priority Queue pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | အရေးကြီးဆုံးသော အလုပ်တွေကို (Critical flows) အာရုံစိုက် လုပ်ဆောင်ပေးနိုင်တဲ့အတွက် system ရဲ့ စိတ်ချရမှုကို မြှင့်တင်ပေးပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | အချိန်နဲ့တပြေးညီ ပြီးဖို့လိုတဲ့ အလုပ်တွေကို ဦးစားပေး လုပ်ဆောင်ပေးပါတယ်။ |

### Example (Azure Service Bus)

Azure မှာဆိုရင် [Azure Service Bus](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-messaging-overview) ကို သုံးပြီး message တစ်ခုချင်းစီမှာ priority သတ်မှတ်နိုင်ပါတယ်။ ဒါမှမဟုတ် queue ၂ ခု ခွဲဆောက်ပြီး Azure Functions ၂ ခုနဲ့ သီးခြားစီ (Dedicated) ကိုင်တွယ်ခိုင်းတာမျိုးလည်း လုပ်နိုင်ပါတယ်။

![Diagram that shows how to implement a priority queue by using Service Bus.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/priority-queue-example.svg)

### Related Resources
*   [Competing Consumers pattern](competing-consumers-pattern.md)
*   [Throttling pattern](throttling-pattern.md)

အချုပ်ပြောရရင် Priority Queue Pattern ဆိုတာ အရေးကြီးတဲ့ အလုပ်တွေကို အမြန်ဆုံးနဲ့ အထိရောက်ဆုံး လုပ်ဆောင်ပေးခြင်းအားဖြင့် business လိုအပ်ချက်တွေကို အမိအရ ဖြည့်ဆည်းပေးနိုင်တဲ့ အလွန်အရေးကြီးတဲ့ နည်းဗျူဟာတစ်ခု ဖြစ်ပါတယ်။
