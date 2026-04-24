# Scheduler Agent Supervisor Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ distributed system (နေရာအနှံ့မှာ ပြန့်နေတဲ့ system) တွေမှာ အလုပ်တွေကို စနစ်တကျ စီမံခန့်ခွဲပေးပြီး၊ တစ်ခုခု ပျက်သွားရင်လည်း အလိုအလျောက် ပြန်ပြင်ပေးနိုင်တဲ့ (Self-healing) **Scheduler Agent Supervisor Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ဥပမာပေးရရင် "ဆောက်လုပ်ရေး လုပ်ငန်းခွင်တစ်ခုမှာ အလုပ်တွေကို အချိန်ဇယားဆွဲပေးတဲ့ မန်နေဂျာ (Scheduler)၊ တကယ့် အလုပ်ကို လုပ်တဲ့ အလုပ်သမား (Agent) နဲ့၊ အလုပ်သမားတွေ အလုပ်ပြီးမပြီး လိုက်ကြည့်ပြီး အဆင်မပြေရင် ဝင်ပြင်ပေးတဲ့ ကြီးကြပ်ရေးမှူး (Supervisor) တို့ စုပေါင်း လုပ်ဆောင်သလိုမျိုး" ပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Cloud application တွေမှာ အလုပ်တစ်ခုပြီးဖို့ အဆင့်ပေါင်းစုံ လုပ်ရလေ့ရှိပါတယ်။ ဥပမာ - ပစ္စည်းတစ်ခု မှာလိုက်ရင် store ထဲမှာ စစ်မယ်၊ ပိုက်ဆံဖြတ်မယ်၊ ပြီးမှ ပို့ဆောင်ရေးဆီ အကြောင်းကြားမယ်။
ဒီနေရာမှာ -
*   **Remote Service Failures:** တစ်ဖက်က service တွေက network ပြတ်လို့ဖြစ်ဖြစ်၊ ပျက်နေလို့ဖြစ်ဖြစ် အလုပ်မလုပ်နိုင်တာမျိုး ဖြစ်နိုင်ပါတယ်။
*   **Process Failures:** အလုပ်လုပ်နေတုန်း system တစ်ခုခုက crash ဖြစ်သွားရင် အလုပ်က တန်းလန်းကြီး ကျန်နေခဲ့ပါမယ်။
*   **Resiliency:** အလုပ်တစ်ခု ပျက်သွားရင် အကုန်လုံးကို ဖျက်မလား၊ ဒါမှမဟုတ် ပျက်တဲ့နေရာကနေ ပြန်စမလားဆိုတာကို စနစ်တကျ ကိုင်တွယ်ဖို့ လိုပါတယ်။

### Solution (ဘာတွေ ပါဝင်သလဲ?)

ဒီ pattern မှာ အဓိက အခန်းကဏ္ဍ ၃ ခု ရှိပါတယ် -

1.  **Scheduler (အစီအစဉ်ချမှတ်သူ):** အလုပ်တွေကို ဘယ်အစီအစဉ်အတိုင်း လုပ်မလဲဆိုတာ သတ်မှတ်ပါတယ်။ သူက အလုပ်တစ်ခုချင်းစီရဲ့ အခြေအနေ (State) ကို မှတ်ထားပါတယ်။ (ဥပမာ - "မစရသေးဘူး"၊ "လုပ်နေတုန်း"၊ "ပြီးသွားပြီ")။ အလုပ်တစ်ခုကို ဘယ်အချိန်မှာ ပြီးရမယ်ဆိုတဲ့ "Complete-by time" ကိုလည်း သတ်မှတ်ပေးပါတယ်။
2.  **Agent (အလုပ်လုပ်ဆောင်သူ):** တကယ့် အလုပ်ကို လုပ်တဲ့သူပါ။ သူက remote service တွေကို လှမ်းခေါ်တာ၊ resource တွေကို access လုပ်တာတွေ လုပ်ပါတယ်။ သူက retry logic တွေလည်း ကိုယ်တိုင် လုပ်ဆောင်နိုင်ပါတယ်။
3.  **Supervisor (ကြီးကြပ်ရေးမှူး):** သူကတော့ Scheduler မှတ်ထားတဲ့ အခြေအနေတွေကို အမြဲတမ်း လိုက်ကြည့်နေပါတယ်။ အကယ်၍ အလုပ်တစ်ခုက သတ်မှတ်ချိန်ထက် ကျော်နေပြီ (Timed out) သို့မဟုတ် ပျက်နေပြီဆိုရင်၊ အဲဒီအလုပ်ကို ပြန်လုပ်ဖို့ Scheduler ဆီကို ပြန်ပို့ပေးတာ သို့မဟုတ် လိုအပ်တဲ့ ပြုပြင်မှုတွေ လုပ်ခိုင်းတာမျိုး လုပ်ပါတယ်။

![Figure 1 - The actors in the Scheduler Agent Supervisor pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/scheduler-agent-supervisor-pattern.png)

### အလုပ်လုပ်ပုံ အဆင့်ဆင့်

1.  Application က အလုပ်တစ်ခုကို Scheduler ဆီ ပို့လိုက်ပါတယ်။
2.  Scheduler က အဲဒီအလုပ်ရဲ့ အခြေအနေကို **State Store** (Database) ထဲမှာ မှတ်သားလိုက်ပါတယ်။
3.  Scheduler က Agent ဆီကို message ပို့ပြီး အလုပ်ခိုင်းပါတယ်။
4.  Agent က အလုပ်လုပ်ပြီး အောင်မြင်ရင် Scheduler ဆီ အကြောင်းကြားပါတယ်။ Scheduler က State Store ထဲမှာ "ပြီးသွားပြီ" လို့ ပြောင်းမှတ်ပါတယ်။
5.  အကယ်၍ Agent က အလုပ်လုပ်ရင်း ပျက်သွားရင် သို့မဟုတ် ကြာနေရင်၊ Supervisor က State Store ကို ကြည့်ပြီး သိသွားပါလိမ့်မယ်။ Supervisor က အဲဒီအလုပ်ကို ပြန်စဖို့ Scheduler ကို ပြန်ပြောပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Idempotency:** အလုပ်တစ်ခုကို Supervisor က ပြန်လုပ်ခိုင်းတဲ့အခါ အရှေ့မှာ တစ်ပိုင်းတစ်စ ပြီးခဲ့တာတွေ ရှိနိုင်ပါတယ်။ ဒါကြောင့် အလုပ်တွေက ထပ်မနေအောင် (Idempotent ဖြစ်အောင်) ရေးထားဖို့ အရမ်းအရေးကြီးပါတယ်။
*   **Complexity:** ဒီ pattern ကို implement လုပ်ရတာ ခက်ခဲနိုင်ပြီး failure ဖြစ်နိုင်တဲ့ အခြေအနေအားလုံးကို သေချာ စစ်ဆေး (Test) ဖို့ လိုပါတယ်။
*   **Supervisor Frequency:** Supervisor က ဘယ်လောက်ခဏခဏ လိုက်ကြည့်မလဲဆိုတာ စဉ်းစားရပါမယ်။ အရမ်းခဏခဏကြည့်ရင် system ကို ဝန်ပိစေပြီး၊ အရမ်းကြာမှကြည့်ရင်တော့ error တွေကို သိဖို့ ကြာနေပါလိမ့်မယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   အဆင့်ပေါင်းစုံ ပါဝင်တဲ့ background jobs တွေ (ဥပမာ - Order processing, Resource provisioning) မှာ။
*   Distributed environment မှာ system ကို ပိုမိုခိုင်မာစေချင်တဲ့ (Resilient ဖြစ်စေချင်တဲ့) အခါ။
*   အလုပ်တွေ ပျက်သွားရင် အလိုအလျောက် ပြန်လည် လုပ်ဆောင်ပေးစေချင်တဲ့အခါ။

### Workload Design

Scheduler Agent Supervisor pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | ကျန်းမာရေး စစ်ဆေးမှုတွေကို သုံးပြီး ပျက်နေတဲ့ အလုပ်တွေကို ကျန်းမာတဲ့ agent ဆီ လွှဲပြောင်းပေးနိုင်တဲ့အတွက် system ကို self-healing ဖြစ်စေပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | အလုပ်တွေကို capacity ရှိတဲ့ agent တွေဆီ လမ်းကြောင်းပြောင်းပေးနိုင်သလို၊ အရေးကြီးတဲ့ အလုပ်တွေကိုလည်း ဦးစားပေး လုပ်ဆောင်ပေးနိုင်ပါတယ်။ |

### Related Resources
*   [Retry pattern](retry-pattern.md)
*   [Circuit Breaker pattern](circuit-breaker-pattern.md)
*   [Compensating Transaction pattern](compensating-transaction-pattern.md)
*   [Leader Election pattern](leader-election-pattern.md)

အချုပ်ပြောရရင် Scheduler Agent Supervisor Pattern ဆိုတာ cloud application တွေမှာ အလုပ်တွေကို အောင်မြင်စွာ ပြီးမြောက်နိုင်အောင် စနစ်တကျ ကြီးကြပ်ပေးပြီး၊ ဘယ်လို အခက်အခဲမျိုး ကြုံရပါစေ system ကို မရပ်တန့်သွားအောင် ကာကွယ်ပေးတဲ့ အလွန်အစွမ်းထက်တဲ့ architecture တစ်ခု ဖြစ်ပါတယ်။
