# Choreography Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ system တစ်ခုလုံးကို ထိန်းချုပ်မယ့် ဗဟိုချက် (Central orchestrator) မထားဘဲ service တစ်ခုချင်းစီက ကိုယ်တိုင် ဆုံးဖြတ်ပြီး အလုပ်လုပ်ကြတဲ့ **Choreography Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ဥပမာပေးရရင် "ကပွဲတစ်ခုမှာ ကပြသူတွေက choreography အတိုင်း သူ့အလှည့်နဲ့သူ ဘာလုပ်ရမလဲဆိုတာ သိပြီး ဝိုင်းကပြကြတာ" မျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Cloud-based application တွေကို တည်ဆောက်တဲ့အခါ microservices လေးတွေ အများကြီး ခွဲပြီး တည်ဆောက်လေ့ ရှိပါတယ်။ အဲဒီ service တွေ အချင်းချင်း အလုပ်လုပ်ဖို့အတွက် ပုံမှန်အားဖြင့် **Orchestration Pattern** ကို သုံးတတ်ကြပါတယ်။ Orchestration မှာဆိုရင် ဗဟိုမှာ ထိန်းချုပ်တဲ့ "Orchestrator" service တစ်ခု ရှိမယ်၊ သူကမှ တခြား service တွေကို ဘာလုပ်ပါ၊ ညာလုပ်ပါဆိုပြီး အမိန့်ပေးတာမျိုးပါ။

![A diagram of a workflow that uses a central orchestrator to process requests.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/orchestrator.png)

ဒါပေမဲ့ Orchestration မှာ အခက်အခဲတွေ ရှိလာနိုင်ပါတယ်:
*   **Bottleneck:** Requests တွေ အရမ်းများလာရင် ဗဟိုက orchestrator မှာ ဝန်ပိပြီး system တစ်ခုလုံး နှေးသွားနိုင်ပါတယ်။
*   **Single Point of Failure:** Orchestrator သာ ပျက်သွားရင် system တစ်ခုလုံး အလုပ်မလုပ်တော့ပါဘူး။
*   **Complexity:** Service တွေ ပိုများလာလေလေ၊ orchestrator ထဲမှာ အလုပ်တွေကို လိုက်ချိတ်ရတာ ပိုရှုပ်ထွေးလာလေလေပါပဲ။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

Choreography Pattern မှာတော့ ဗဟိုက ထိန်းချုပ်မှုကို ဖျက်လိုက်ပြီး workflow logic တွေကို service တွေဆီမှာပဲ ခွဲဝေထားလိုက်ပါတယ်။ Service တစ်ခုချင်းစီက ဘယ်အချိန်မှာ အလုပ်လုပ်ရမလဲဆိုတာကို သူတို့ဘာသာ ဆုံးဖြတ်ကြပါတယ်။

အများအားဖြင့်တော့ ဒါကို **Message Broker** (ဥပမာ - Service Bus, RabbitMQ) သုံးပြီး implement လုပ်ကြပါတယ်။

![A diagram that shows how a message broker processes a request.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/choreography-pattern.png)

1.  Client က request တစ်ခု ပို့လိုက်ရင် message broker ထဲကို ရောက်သွားပါတယ်။
2.  Service တွေက broker ထဲက message တွေကို စောင့်ကြည့်ပြီး သူတို့နဲ့ဆိုင်တဲ့ message ဆိုရင် ယူပြီး အလုပ်လုပ်ပါတယ်။
3.  အလုပ်ပြီးသွားရင် "အောင်မြင်ကြောင်း" ဒါမှမဟုတ် "နောက်တစ်ဆင့် လုပ်ဖို့" message ကို broker ထဲ ပြန်ထည့်ပေးပါတယ်။
4.  တခြား service တစ်ခုက အဲဒီ message ကို မြင်တဲ့အခါ သူ့အလုပ်ကို သူ ဆက်လုပ်ပါတယ်။

ဒီနည်းလမ်းမှာ service တွေက တစ်ခုနဲ့တစ်ခု တိုက်ရိုက် စကားပြောစရာ မလိုတော့ဘဲ broker ကနေတစ်ဆင့် အလုပ်လုပ်ကြတာ ဖြစ်ပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Error Handling:** ဗဟိုက ထိန်းချုပ်သူ မရှိတဲ့အတွက် အလုပ်တစ်ခုခု မှားသွားရင် အရင်လုပ်ထားတာတွေကို ပြန်ပြင် (Undo) ဖို့ [Compensating Transactions](compensating-transaction-pattern.md) တွေ လိုအပ်ပါတယ်။
*   **Complexity at Scale:** Service တွေ အရမ်းများလာရင် ဘယ်သူက ဘာလုပ်နေလဲဆိုတာကို စောင့်ကြည့်ဖို့ (Monitoring) ခက်ခဲလာနိုင်ပါတယ်။ ဒါကြောင့် Distributed Tracing တွေကို သုံးဖို့ လိုအပ်ပါတယ်။
*   **Parallelism vs Sequence:** အလုပ်တွေကို ပြိုင်တူ လုပ်တဲ့အခါမှာတော့ အဆင်ပြေပေမဲ့၊ အစဉ်လိုက် (Sequence) လုပ်ရမယ့်အခါမျိုးမှာတော့ logic တွေက နည်းနည်း ရှုပ်ထွေးနိုင်ပါတယ်။

![A flowchart that shows how the choreography pattern handles error.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/choreography-pattern-handling-errors.png)

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Service တစ်ခုချင်းစီက သီးခြားလွတ်လပ်စွာ အလုပ်လုပ်နိုင်တဲ့အခါ။
*   Service တွေကို ခဏခဏ update လုပ်ဖို့ သို့မဟုတ် အသစ်တွေ ထပ်ထည့်ဖို့ လိုအပ်တဲ့အခါ (Choreography က loose coupling ဖြစ်လို့ ပိုလွယ်ကူပါတယ်)။
*   ဗဟိုက orchestrator ကြောင့် performance bottleneck ဖြစ်နေတဲ့အခါ။
*   Serverless architecture တွေ သုံးတဲ့အခါ။

### ဘယ်အချိန်မှာ မသုံးသင့်ဘူးလဲ?

*   System က အရမ်းရှုပ်ထွေးပြီး ဗဟိုကနေ တစုတစည်းတည်း ထိန်းချုပ်ဖို့ လိုအပ်တဲ့အခါ။
*   Service အချင်းချင်း တိုက်ရိုက် စကားပြောဖို့ လိုအပ်နေတဲ့အခါ။

### Workload Design

Choreography pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | ဗဟိုက ထိန်းချုပ်မှုကို ဖယ်ထုတ်လိုက်တဲ့အတွက် bottleneck တွေကို လျှော့ချပေးနိုင်ပြီး system တစ်ခုလုံးရဲ့ scalability ကို တိုးတက်စေပါတယ်။ |

### Example

အောက်က ပုံမှာဆိုရင် package တစ်ခု ပို့ဆောင်တဲ့ process ကို Choreography pattern နဲ့ ပြထားတာပါ။

![Diagram of an event-driven, cloud-native example workload that implements the Choreography pattern.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/choreography-example.png)

1.  **Ingestion Service:** Client ရဲ့ request ကို လက်ခံပြီး message ပို့လိုက်ပါတယ်။
2.  **Package Service & Drone Scheduler:** Message ကို မြင်တဲ့အခါ package ကို အဆင်သင့်လုပ်တာနဲ့ drone စီစဉ်တာတွေကို ပြိုင်တူ လုပ်ဆောင်ကြပါတယ်။
3.  **Delivery Service:** Package လည်း အဆင်သင့်ဖြစ်၊ Drone လည်း ရပြီဆိုမှ ပို့ဆောင်မှုကို စတင်ပါတယ်။

ဒီနေရာမှာ တစ်ခုနဲ့တစ်ခု တိုက်ရိုက် မခေါ်ဘဲ Message Bus ကနေတစ်ဆင့်ပဲ အလုပ်လုပ်သွားကြတာ ဖြစ်ပါတယ်။

### Related Resources
*   [Compensating Transaction pattern](compensating-transaction-pattern.md)
*   [Asynchronous Request-Reply pattern](asynchronous-request-reply-pattern.md)
*   [Saga pattern](saga-pattern.md)

အချုပ်ပြောရရင် Choreography Pattern ဆိုတာ system ကို ပိုပြီး လွတ်လပ်စေ၊ scale လုပ်ရ ပိုလွယ်စေတဲ့အပြင် performance ပိုကောင်းအောင် ကူညီပေးတဲ့ ခေတ်မီတဲ့ architecture ပုံစံတစ်ခု ဖြစ်ပါတယ်။
