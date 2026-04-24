# Saga Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ microservices တွေကြားမှာ data တွေ တပြေးညီ ဖြစ်နေအောင် (Data consistency) စနစ်တကျ စီမံခန့်ခွဲပေးတဲ့ **Saga Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ဥပမာပေးရရင် "ခရီးစဉ်တစ်ခု သွားဖို့အတွက် လေယာဉ်လက်မှတ် ဝယ်တယ်၊ ဟိုတယ် ဘွတ်ကင်လုပ်တယ်၊ ကားငှားတယ်။ ဒီအဆင့်တွေထဲက တစ်ခုခု ပျက်သွားရင် (ဥပမာ - ဟိုတယ် မရတော့ရင်)၊ အရင်လုပ်ထားတဲ့ လေယာဉ်လက်မှတ်ကိုပါ ပြန်ဖျက် (Cancel) ပေးရသလိုမျိုး" ပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Microservices architecture မှာ service တစ်ခုချင်းစီက သူ့ရဲ့ database ကိုယ်စီနဲ့ အလုပ်လုပ်ကြပါတယ်။ (Database-per-microservice)
ပုံမှန် database တစ်ခုတည်းမှာဆိုရင် ACID transaction နဲ့ အလုပ်တစ်ခုလုံး ပြီးမှ အောင်မြင်မယ်၊ တစ်ခုခုမှားရင် အကုန်ပြန်ဖျက် (Rollback) မယ်ဆိုတာ လုပ်လို့ လွယ်ပါတယ်။ ဒါပေမဲ့ microservices တွေမှာကျတော့ database တွေက အများကြီး ဖြစ်နေတဲ့အတွက် ပုံမှန် rollback လုပ်လို့ မရတော့ပါဘူး။

ဥပမာ - Order Service က order တင်လိုက်တယ်၊ ဒါပေမဲ့ Payment Service မှာ ပိုက်ဆံဖြတ်လို့ မရတော့ဘူးဆိုရင်၊ Order Service ရဲ့ database ထဲမှာ တင်ထားတဲ့ order ကို ဘယ်လို ပြန်ဖျက်မလဲ?

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် global transaction တစ်ခုလုံးကို local transactions အဆင့်လေးတွေအဖြစ် ခွဲလိုက်တာကို **Saga** လို့ ခေါ်ပါတယ်။

![Diagram that shows a saga overview.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/saga-overview.png)

အဆင့်တစ်ခုချင်းစီက -
1.  သူ့ရဲ့ database မှာ အလုပ်လုပ်တယ်။
2.  အလုပ်ပြီးရင် နောက်တစ်ဆင့်ကို message သို့မဟုတ် event နဲ့ အကြောင်းကြားတယ်။
3.  အကယ်၍ အလုပ်တစ်ခုခု ပျက်သွားရင် အရှေ့က ပြီးခဲ့တဲ့ အဆင့်တွေကို ပြန်ဖျက်ဖို့ **Compensating Transaction** (လျော်ကြေးပေးတဲ့ အလုပ်) တွေကို လုပ်ဆောင်ပါတယ်။

### Implementation Approaches (Saga ကို ဘယ်လို တည်ဆောက်မလဲ?)

နည်းလမ်း ၂ မျိုး ရှိပါတယ် -

#### ၁။ Choreography (အချင်းချင်း အသိပေးခြင်း)
ဗဟိုကနေ ထိန်းချုပ်မယ့်သူ မရှိပါဘူး။ Service တစ်ခုချင်းစီက အလုပ်ပြီးရင် event ထုတ်လွှင့် (Publish) တယ်၊ တခြား service တွေက အဲဒီ event ကို နားထောင် (Subscribe) ပြီး သူတို့ အလုပ် ဆက်လုပ်ကြတာပါ။
*   **Pros:** ရိုးရှင်းတယ်၊ components တွေကြားမှာ dependency နည်းတယ်။
*   **Cons:** အဆင့်တွေ အရမ်းများလာရင် ဘယ်သူက ဘာလုပ်နေလဲဆိုတာ ခြေရာခံဖို့ ခက်ခဲပါတယ်။

![Diagram that shows a saga by using choreography.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/choreography-pattern.png)

#### ၂။ Orchestration (ဗဟိုက ထိန်းချုပ်ခြင်း)
ဗဟိုမှာ **Orchestrator** ဆိုတဲ့ component တစ်ခု ရှိပါတယ်။ သူကပဲ "မင်းဒါလုပ်၊ ပြီးရင် မင်းဟိုဟာလုပ်" ဆိုပြီး service တွေကို အမိန့်ပေးပါတယ်။ တစ်ခုခု ပျက်သွားရင်လည်း သူကပဲ လိုက်ပြီး compensation တွေ လုပ်ခိုင်းပါတယ်။
*   **Pros:** ရှုပ်ထွေးတဲ့ အလုပ်တွေအတွက် သင့်တော်တယ်၊ workflow တစ်ခုလုံးကို တစ်နေရာတည်းက မြင်ရတယ်။
*   **Cons:** Orchestrator ပျက်သွားရင် တစ်ခုလုံး ရပ်သွားနိုင်တဲ့ (Single point of failure) အန္တရာယ် ရှိပါတယ်။

![Diagram that shows a saga using orchestration.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/orchestrator.png)

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Design Mindset:** Saga ကို သုံးမယ်ဆိုရင် transactional consistency ထက် eventual consistency (ခဏနေမှ အကုန်တူညီသွားမယ်) ဆိုတာကို လက်ခံထားဖို့ လိုပါတယ်။
*   **Debugging:** ပြဿနာတစ်ခုခု တက်လာရင် ဘယ် service ရဲ့ ဘယ်အဆင့်မှာ ဖြစ်တာလဲဆိုတာ ရှာရတာ (Tracing) ခက်ခဲနိုင်ပါတယ်။
*   **Idempotency:** Retry လုပ်တဲ့အခါ အလုပ်တွေ ထပ်မနေအောင် service တွေက idempotent ဖြစ်ဖို့ လိုပါတယ်။
*   **Data Anomalies:** Service တစ်ခုက အလုပ်လုပ်နေတုန်း တခြားသူက data ကို လာဖတ်ရင် မပြီးပြတ်သေးတဲ့ data တွေကို မြင်သွားနိုင်တာ (Dirty reads) မျိုး ရှိတတ်ပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Microservices တွေကြားမှာ data consistency ကို လိုချင်တဲ့အခါ။
*   အလုပ်တစ်ခု ပျက်သွားရင် အရှေ့က အဆင့်တွေကို စနစ်တကျ ပြန်ဖျက် (Rollback) ပေးဖို့ လိုအပ်တဲ့အခါ။
*   Distributed system တွေမှာ global transactions တွေကို ကိုင်တွယ်ချင်တဲ့အခါ။

### Related Resources
*   [Choreography pattern](choreography-pattern.md)
*   [Compensating Transaction pattern](compensating-transaction-pattern.md)
*   [Retry pattern](retry-pattern.md)
*   [Circuit Breaker pattern](circuit-breaker-pattern.md)

အချုပ်ပြောရရင် Saga Pattern ဆိုတာ microservices ကမ္ဘာမှာ ရှုပ်ထွေးလှတဲ့ အလုပ်တွေကို စနစ်တကျနဲ့ အောင်မြင်စွာ ပြီးမြောက်နိုင်အောင်၊ သို့မဟုတ် တစ်ခုခုမှားယွင်းခဲ့ရင်လည်း system ကို မူလအခြေအနေအတိုင်း ပြန်လည်ရောက်ရှိအောင် ကူညီပေးတဲ့ အလွန်အရေးကြီးတဲ့ နည်းဗျူဟာတစ်ခု ဖြစ်ပါတယ်။
