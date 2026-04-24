# Circuit Breaker Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ system တစ်မှာ error တက်နေတဲ့ အပိုင်းကို request တွေ ထပ်မပို့မိအောင် ခေတ္တဖြတ်တောက်ပေးပြီး system တစ်ခုလုံး ပြိုလဲမသွားအောင် ကာကွယ်ပေးတဲ့ **Circuit Breaker Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အိမ်တွေမှာ သုံးတဲ့ မီးခလုတ် (Circuit Breaker) နဲ့ ပုံစံတူ စဉ်းစားကြည့်လို့ ရပါတယ်။ မီးအားတွေ အရမ်းများလာရင် ဒါမှမဟုတ် ရှော့ဖြစ်ရင် ခလုတ်ကျသွားသလိုမျိုးပေါ့။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Cloud-based system တွေမှာ service တစ်ခုနဲ့တစ်ခု ချိတ်ဆက်တဲ့အခါ ခေတ္တခဏ ဖြစ်တတ်တဲ့ fault တွေ (Transient faults) ကြုံရတတ်ပါတယ်။ ဥပမာ - network ခဏနှေးတာမျိုး၊ သို့မဟုတ် resource ခဏပြည့်နေတာမျိုးပေါ့။ ဒါမျိုးဆိုရင် [Retry Pattern](retry-pattern.md) ကို သုံးပြီး နောက်တစ်ခါ ပြန်ကြိုးစားကြည့်ရင် အဆင်ပြေသွားတတ်ပါတယ်။

ဒါပေမဲ့ တချို့ error တွေက ပြင်ဖို့ အချိန်အများကြီး ယူရတတ်ပါတယ်။ ဥပမာ - service တစ်ခုလုံး ဒေါင်းသွားတာမျိုးပေါ့။ ဒီလို အခြေအနေမှာ retry တွေ ထပ်ခါတလဲလဲ လုပ်နေရင်:
*   Application က အလုပ်မဖြစ်မယ့် အရာကိုပဲ စောင့်နေရလို့ user ဆီမှာ နှေးသွားမယ်။
*   Backend ဘက်မှာလည်း request တွေ ပိုများလာပြီး error ကနေ ပြန်နာလန်ထူဖို့ ပိုခက်ခဲသွားစေပါတယ်။
*   System ရဲ့ critical resources တွေ (Memory, threads, connections) က အဲဒီ request တွေမှာ ပိတ်မိနေပြီး တခြား အလုပ်လုပ်နေတဲ့ အစိတ်အပိုင်းတွေကိုပါ ထိခိုက်စေပါတယ် (Cascading failure)။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

Circuit Breaker က ကြားခံ proxy အနေနဲ့ အလုပ်လုပ်ပေးပါတယ်။ သူက မကြာသေးခင်က ဖြစ်ပျက်ခဲ့တဲ့ failure တွေကို စောင့်ကြည့်ပြီး error တက်နိုင်ခြေ များနေရင် request တွေကို ရှေ့ဆက်မလွှတ်တော့ဘဲ ချက်ချင်း "အဆင်မပြေပါ" လို့ ပြန်ပြောလိုက်ပါတယ်။

သူ့မှာ အဓိက အခြေအနေ (States) ၃ ခု ရှိပါတယ်။

![Diagram that shows the circuit breaker states.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/circuit-breaker-diagram.png)

1.  **Closed (ပိတ်ထားသည်):** ဒါက ပုံမှန် အခြေအနေပါ။ Request တွေကို service ဆီ ပေးသွားခွင့်ပြုပါတယ်။ အကယ်၍ error တက်ရင် သူက မှတ်ထားပါတယ်။ သတ်မှတ်ထားတဲ့ ပမာဏထက် ကျော်သွားရင်တော့ **Open** state ကို ပြောင်းသွားပါမယ်။
2.  **Open (ဖွင့်ထားသည်):** ဒါက ခလုတ်ကျသွားတဲ့ အခြေအနေပါ။ Request တွေကို service ဆီ ပေးမသွားတော့ဘဲ ချက်ချင်း error ပြန်ပေးပါတယ်။ ဒါက service ကို နားခွင့်ပေးလိုက်တာပါ။ သတ်မှတ်ထားတဲ့ အချိန်တစ်ခု (Timeout) ပြည့်ရင်တော့ **Half-Open** ကို ပြောင်းသွားပါမယ်။
3.  **Half-Open (တစ်ဝက်ပိတ်ထားသည်):** ဒါက service ပြန်ကောင်းမကောင်း စမ်းသပ်တဲ့ အခြေအနေပါ။ Request အနည်းငယ်ကိုပဲ စမ်းပြီး လွှတ်ကြည့်ပါတယ်။ အဲဒီ request တွေ အောင်မြင်ရင်တော့ ပြန်ကောင်းသွားပြီလို့ ယူဆပြီး **Closed** ကို ပြန်ပြောင်းပါတယ်။ အကယ်၍ တစ်ခုခု ထပ်မှားရင်တော့ **Open** ကို ချက်ချင်း ပြန်သွားပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Exception Handling:** Circuit ပွင့်နေတဲ့အချိန်မှာ user ဆီကို error ချက်ချင်း ပြန်ပေးရမလား၊ ဒါမှမဟုတ် cached data အဟောင်းတစ်ခုခု ပြပေးရမလားဆိုတာ (Fallback logic) စဉ်းစားထားရပါမယ်။
*   **Types of Exceptions:** ဘယ်လို error မျိုး တက်ရင် circuit ဖြတ်မလဲဆိုတာ သတ်မှတ်ရပါမယ်။ ဥပမာ - network error ဆိုရင် ခလုတ်ချမယ်၊ ဒါပေမဲ့ user ကြောင့်ဖြစ်တဲ့ validation error မျိုးဆိုရင်တော့ ခလုတ်မချသင့်ပါဘူး။
*   **Monitoring:** Circuit ရဲ့ state ပြောင်းလဲမှုတွေကို သေချာ စောင့်ကြည့် (Logging/Alerting) ဖို့ လိုအပ်ပါတယ်။ ဒါမှ ဘယ်အချိန်မှာ service တွေ ပြဿနာတက်နေလဲဆိုတာ Admin က သိမှာပါ။
*   **Concurrency:** Application instances တွေ အများကြီးက service တစ်ခုတည်းကို သုံးနေရင် circuit breaker ရဲ့ state ကို ဘယ်လို မျှဝေသုံးမလဲဆိုတာ (Distributed circuit breaker) စဉ်းစားရပါမယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Remote service တွေဆီက error ကြောင့် ကိုယ့်ရဲ့ system တစ်ခုလုံး ပြိုလဲမသွားအောင် ကာကွယ်ချင်တဲ့အခါ။
*   နှေးကွေးနေတဲ့ dependency တွေကြောင့် system performance ကျမသွားအောင် လုပ်ချင်တဲ့အခါ။

### ဘယ်အချိန်မှာ မသုံးသင့်ဘူးလဲ?

*   Application ထဲက memory ထဲမှာရှိတဲ့ data တွေကို access လုပ်တဲ့အခါ (Local call တွေအတွက် မလိုအပ်ပါဘူး)။
*   Retry logic တစ်ခုတည်းနဲ့တင် လုံလောက်နေတဲ့ အခြေအနေမျိုးတွေမှာ။

### Workload Design

Circuit Breaker pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | ဒီ pattern က dependency တွေမှာ ပြဿနာတက်တဲ့အခါ system တစ်ခုလုံးကို Cascading failure မဖြစ်အောင် တားဆီးပေးတဲ့အတွက် system ရဲ့ reliability ကို သိသိသာသာ တိုးတက်စေပါတယ်။ |
| [Operational Excellence](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/checklist) | Circuit state တွေကို စောင့်ကြည့်ခြင်းအားဖြင့် system ရဲ့ ကျန်းမာရေးအခြေအနေကို ပိုပြီး တိကျစွာ သိရှိနိုင်ပြီး ပြဿနာတွေကို မြန်မြန်ဆန်ဆန် ဖြေရှင်းနိုင်ပါတယ်။ |

### Example

အောက်က ပုံမှာဆိုရင် Azure Cosmos DB မှာ request တွေ များလွန်းလို့ `429 (Too Many Requests)` error တွေ တက်လာတဲ့အခါ Circuit Breaker က ခလုတ်ချလိုက်ပြီး user ကို "ခဏစောင့်ပါ" သို့မဟုတ် cached data တွေ ပြပေးနေတဲ့ ပုံစံ ဖြစ်ပါတယ်။

![Diagram that shows Azure Cosmos DB and a circuit breaker implementation in Azure App Service.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/circuit-breaker-pattern.svg)

### Related Resources
*   [Retry pattern](retry-pattern.md)
*   [Bulkhead pattern](bulkhead-pattern.md)
*   [Health Endpoint Monitoring pattern](health-endpoint-monitoring-pattern.md)

အချုပ်ပြောရရင် Circuit Breaker Pattern ဆိုတာ system ရဲ့ fault တွေကို ကိုင်တွယ်တဲ့နေရာမှာ ပိုပြီး တည်ငြိမ်မှု ရှိစေဖို့နဲ့ error တက်နေတဲ့ service တွေကို ပြန်ပြီး နာလန်ထူခွင့်ပေးတဲ့ အလွန်အရေးကြီးတဲ့ လုံခြုံရေး ယန္တရားတစ်ခု ဖြစ်ပါတယ်။
