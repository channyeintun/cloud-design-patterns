# Sequential Convoy Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ ဆက်စပ်နေတဲ့ message တွေကို သတ်မှတ်ထားတဲ့ အစီအစဉ်အတိုင်း (FIFO - First-In-First-Out) တစ်ခုပြီးမှတစ်ခု အလုပ်လုပ်စေပြီး၊ တခြားမသက်ဆိုင်တဲ့ အုပ်စုတွေကိုတော့ မစောင့်ခိုင်းဘဲ ပြိုင်တူအလုပ်လုပ်စေတဲ့ **Sequential Convoy Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ဥပမာပေးရရင် "ဘဏ်တစ်ခုမှာ လူတွေတန်းစီတဲ့အခါ တန်းစီတဲ့ အစီအစဉ်အတိုင်း ဝန်ဆောင်မှုပေးပေမဲ့၊ ကောင်တာတွေအများကြီး ခွဲထားတဲ့အတွက် တစ်ယောက်ချင်းစီကို မတူညီတဲ့ ကောင်တာတွေမှာ တစ်ပြိုင်တည်း ဝန်ဆောင်မှု ပေးနိုင်သလိုမျိုး" ပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Distributed system တွေမှာ အလုပ်တွေကို မြန်မြန်ပြီးဖို့အတွက် consumer တွေအများကြီး ခွဲပြီး run လေ့ရှိပါတယ် (Competing Consumers pattern)။ ဒါပေမဲ့ တချို့အလုပ်တွေက အစီအစဉ် (Order) မှန်ဖို့ အရမ်းအရေးကြီးပါတယ် -
*   **Order Tracking:** Order တစ်ခုကို "ဖန်တီးမယ် (Create)"၊ "ငွေချေမယ် (Pay)"၊ "ပစ္စည်းပို့မယ် (Ship)" ဆိုတဲ့ အဆင့်တွေက အစီအစဉ်အတိုင်း ဖြစ်ရပါမယ်။ ငွေမချေရသေးဘဲ ပစ္စည်းပို့တဲ့ အဆင့်က အရင်သွားလုပ်လို့ မရပါဘူး။
*   **Scale and Performance:** အစီအစဉ် မှန်စေချင်လို့ တစ်ကြိမ်မှာ တစ်ခုပဲ လုပ်ခိုင်းရင် (Single worker) system က အရမ်းနှေးသွားပါလိမ့်မယ်။

ပြဿနာက message တွေအားလုံးကို queue တစ်ခုတည်းမှာ ရောထည့်ထားပြီး၊ အဲဒီ queue ထဲမှာ မတူညီတဲ့ order တွေရဲ့ message တွေက ရောထွေးနေတာ ဖြစ်ပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် ဆက်စပ်နေတဲ့ message တွေကို **Categories** (ဥပမာ - Order ID) အလိုက် ခွဲခြားပြီး၊ listener က တစ်ကြိမ်မှာ category တစ်ခုကနေ message တစ်ခုစီကိုပဲ သော့ခတ် (Lock) ပြီး ဆွဲထုတ်ရပါမယ်။

![Diagram of Sequential Convoy pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/sequential-convoy-overall.png)

အလုပ်လုပ်ပုံကတော့ -
1.  **Categorization:** Message တွေကို category တစ်ခုခု (ဥပမာ - Session ID) နဲ့ သတ်မှတ်ပေးလိုက်ပါတယ်။
2.  **Locking:** Consumer တစ်ယောက်က Session ID တစ်ခုကို စပြီး ကိုင်တွယ်လိုက်ပြီဆိုရင်၊ အဲဒီ session နဲ့ ဆိုင်တဲ့ တခြား message တွေကို တခြားသူတွေ ယူလို့မရအောင် broker က lock ချပေးလိုက်ပါတယ်။
3.  **Sequential Processing:** အဲဒီ session အတွက် message တစ်ခု ပြီးသွားပြီဆိုမှ နောက်တစ်ဆင့်ကို ဆက်လုပ်ပါတယ်။
4.  **Parallelism:** မတူညီတဲ့ session တွေကိုတော့ တခြား consumer တွေက တစ်ပြိုင်တည်း (Parallel) အလုပ်လုပ်နိုင်ပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Category Selection:** ဘယ်အရာအပေါ်မှာ မူတည်ပြီး scale လုပ်မလဲဆိုတာ သေချာရွေးချယ်ပါ။ (ဥပမာ - Order ID သို့မဟုတ် Customer ID)။
*   **Throughput:** Message အရေအတွက်က သိန်း၊ သန်းနဲ့ချီပြီး အရမ်းများနေရင် FIFO လိုအပ်ချက်က system ရဲ့ scale ကို ကန့်သတ်ချက် ဖြစ်စေနိုင်ပါတယ်။
*   **Sequence Numbers:** Network latency ကြောင့် message တွေက queue ထဲကို ရှေ့နောက်မှားပြီး ရောက်လာနိုင်ပါတယ်။ ဒါကြောင့် message ထဲမှာ sequence number (စဉ်နံပါတ်) တွေ ထည့်ထားသင့်ပါတယ်။
*   **Poison Messages:** Message တစ်ခုက error ဖြစ်ပြီး အလုပ်မလုပ်နိုင်ရင် နောက်က message တွေပါ ပိတ်မိနေနိုင်ပါတယ်။ ဒါကြောင့် error handling ကို သေချာလုပ်ဖို့ လိုပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Message တွေကို ရောက်လာတဲ့ အစီအစဉ်အတိုင်း လုပ်ဆောင်ဖို့ လိုအပ်တဲ့အခါ။
*   Message တွေကို categories အလိုက် ခွဲခြားနိုင်ပြီး၊ category တစ်ခုစီက သီးခြား scale unit အနေနဲ့ အလုပ်လုပ်နိုင်တဲ့အခါ။

### Workload Design

Sequential Convoy pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | Message အစီအစဉ် မှားယွင်းမှုကြောင့် ဖြစ်ပေါ်တတ်တဲ့ race conditions တွေနဲ့ ရှုပ်ထွေးတဲ့ error တွေကို ဖယ်ရှားပေးပါတယ်။ |

### Example (Azure Service Bus)

Azure မှာဆိုရင် [Azure Service Bus Message Sessions](https://learn.microsoft.com/en-us/azure/service-bus-messaging/message-sessions) ကို သုံးပြီး ဒီ pattern ကို အလွယ်တကူ implement လုပ်နိုင်ပါတယ်။ Message ပို့တဲ့အခါ `SessionId` ကို Order ID အဖြစ် သတ်မှတ်ပေးလိုက်ရုံပါပဲ။ Listener ကတော့ အဲဒီ session တစ်ခုလုံး ပြီးတဲ့အထိ lock ယူထားပြီး အစီအစဉ်အတိုင်း လုပ်ဆောင်သွားမှာ ဖြစ်ပါတယ်။

### Related Resources
*   [Competing Consumers pattern](competing-consumers-pattern.md)
*   [Priority Queue pattern](priority-queue-pattern.md)

အချုပ်ပြောရရင် Sequential Convoy Pattern ဆိုတာ အလုပ်တွေရဲ့ အစီအစဉ် (Order) ကိုလည်း ထိန်းသိမ်းချင်တယ်၊ တစ်ဖက်မှာလည်း စွမ်းဆောင်ရည် (Scale) ကိုလည်း မလျှော့ချချင်တဲ့အခါမှာ သုံးရမယ့် အလွန်ထိရောက်တဲ့ နည်းဗျူဟာတစ်ခု ဖြစ်ပါတယ်။
