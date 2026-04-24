# Publisher-Subscriber Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ message ပို့တဲ့သူ (Publisher) နဲ့ လက်ခံတဲ့သူ (Subscriber) ကြားမှာ တစ်ယောက်နဲ့တစ်ယောက် တိုက်ရိုက်သိစရာမလိုဘဲ အချက်အလက်တွေကို ဝေမျှပေးတဲ့ **Publisher-Subscriber Pattern** (Pub/Sub) အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ဥပမာပေးရရင် "သတင်းစာတိုက် တစ်ခုက သတင်းတွေ ထုတ်ဝေလိုက်ရင်၊ ဘယ်သူတွေ ဖတ်မလဲဆိုတာ သူ လိုက်မှတ်နေစရာ မလိုပါဘူး။ ဖတ်ချင်တဲ့သူ (Subscriber) က သတင်းစာကို ဝယ်ဖတ်လိုက်ရုံပါပဲ" မျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Cloud-based system တွေမှာ components တွေက တစ်ခုနဲ့တစ်ခု စကားပြောဖို့ လိုပါတယ်။ အကယ်၍ ပို့တဲ့သူက လက်ခံတဲ့သူအားလုံးကို တိုက်ရိုက်လှမ်းပို့နေရမယ်ဆိုရင် -
*   **Tight Coupling:** ပို့တဲ့သူက လက်ခံတဲ့သူတိုင်းရဲ့ address နဲ့ identity ကို သိနေရပါတယ်။ လက်ခံတဲ့သူအသစ် တိုးလာရင် ပို့တဲ့သူဘက်မှာ code လိုက်ပြင်ရပါတယ်။
*   **Scalability:** လက်ခံတဲ့သူတွေ အရမ်းများလာရင် ပို့တဲ့သူက တစ်ယောက်ချင်းစီကို လိုက်ပို့နေရလို့ ဝန်ပိပြီး နှေးသွားပါမယ်။
*   **Reliability:** လက်ခံတဲ့သူတစ်ယောက်က offline ဖြစ်နေရင် ပို့တဲ့သူက ဘယ်လိုလုပ်မလဲဆိုတာကို ကိုယ်တိုင် စီမံနေရပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် ကြားထဲမှာ **Message Broker** သို့မဟုတ် **Event Bus** တစ်ခု ခံလိုက်တာပါ။

![The diagram shows a publish-subscribe pattern that uses a message broker.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/publish-subscribe.png)

အလုပ်လုပ်ပုံ အဆင့်ဆင့် -
1.  **Publisher:** အချက်အလက်ပို့တဲ့သူက message ကို format တစ်ခုနဲ့ ထုပ်ပိုးပြီး broker ဆီကို ပို့လိုက်ပါတယ်။ ဘယ်သူတွေ လက်ခံမလဲဆိုတာ သူ မသိပါဘူး။
2.  **Message Broker:** Broker က ရလာတဲ့ message ကို သိမ်းထားပြီး၊ အဲဒီ message အမျိုးအစားကို စိတ်ဝင်စားတဲ့သူတွေအားလုံးဆီကို မိတ္တူပွားပြီး ပို့ပေးပါတယ်။
3.  **Subscriber:** Message လက်ခံချင်တဲ့သူက broker မှာ "ငါ ဒီအကြောင်းအရာကို စိတ်ဝင်စားတယ်" ဆိုပြီး register လုပ်ထားရုံပါပဲ။

### Advantages (အားသာချက်များ)

*   **Decoupling:** ပို့တဲ့သူနဲ့ လက်ခံတဲ့သူက တစ်ယောက်နဲ့တစ်ယောက် မသိကြဘဲ လွတ်လပ်စွာ အလုပ်လုပ်နိုင်ပါတယ်။
*   **Scalability:** လက်ခံတဲ့သူတွေ ဘယ်လောက်ပဲ တိုးတိုး၊ ပို့တဲ့သူဘက်က code ပြင်စရာ မလိုပါဘူး။ Broker ကပဲ ဝေမျှပေးသွားမှာပါ။
*   **Fault Isolation:** လက်ခံတဲ့သူတစ်ယောက် ပျက်သွားရင် ကျန်တဲ့သူတွေကို မထိခိုက်ပါဘူး။ Broker က message တွေကို Subscriber ပြန်တက်လာတဲ့အထိ သိမ်းထားပေးနိုင်ပါတယ်။
*   **Integration:** မတူညီတဲ့ နည်းပညာတွေ၊ platform တွေနဲ့ ရေးထားတဲ့ system တွေကို အလွယ်တကူ ချိတ်ဆက်ပေးနိုင်ပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Security:** ဘယ်သူတွေက message ပို့ခွင့်ရှိလဲ၊ ဘယ်သူတွေက ဖတ်ခွင့်ရှိလဲဆိုတာကို broker မှာ သေချာ ကန့်သတ်ထားရပါမယ်။
*   **Message Ordering:** Message တွေ ရောက်လာတဲ့ အစီအစဉ်က ပို့လိုက်တဲ့ အစီအစဉ်အတိုင်း ဖြစ်ချင်မှ ဖြစ်ပါလိမ့်မယ်။ အစီအစဉ်က အရမ်းအရေးကြီးရင် သတိထားရပါမယ်။
*   **Duplicate Messages:** တစ်ခါတလေ message တစ်ခုတည်းက နှစ်ခါ ရောက်လာနိုင်ပါတယ်။ ဒါကြောင့် Subscriber တွေက **Idempotent** ဖြစ်ဖို့ လိုပါတယ်။ (ဆိုလိုတာက message တစ်ခုတည်းကို နှစ်ခါလုပ်လည်း အဖြေက အတူတူပဲ ဖြစ်နေရပါမယ်)။
*   **Poison Messages:** Message တစ်ခုက မှားနေပြီး subscriber ကို ပျက်သွားစေနိုင်ရင် အဲဒီ message ကို ဖယ်ထုတ်နိုင်မယ့် (Dead-letter queue) စနစ် ရှိရပါမယ်။

### Azure Technologies

Azure မှာ Pub/Sub လုပ်ဖို့ အဓိက သုံးတဲ့ services တွေကတော့ -
*   **Azure Service Bus:** Enterprise-level messaging အတွက် သုံးပါတယ်။ (Topics and Subscriptions)
*   **Azure Event Grid:** Event-driven architecture အတွက် သုံးပါတယ်။ (ဥပမာ - File upload တင်လိုက်ရင် တခြားသူတွေကို အသိပေးတာမျိုး)
*   **Azure Event Hubs:** Data တွေအများကြီး (Telemetry/Logging) ကို stream လုပ်ပြီး ပို့ချင်တဲ့အခါ သုံးပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   System တစ်ခုကနေ အများကြီးကို broadcast လုပ်ချင်တဲ့အခါ။
*   Microservices တွေကြားမှာ တစ်ခုနဲ့တစ်ခု တိုက်ရိုက်မချိတ်ဘဲ (Loose coupling) အလုပ်လုပ်စေချင်တဲ့အခါ။
*   Real-time response မလိုဘဲ နောက်ကွယ်မှာ အလုပ်လုပ်ခိုင်းချင်တဲ့အခါ။

### Workload Design

Publisher-Subscriber pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | Components တွေကြားက တိုက်ရိုက် dependency တွေကို ဖယ်ရှားပေးပြီး component တစ်ခုပျက်ရင် တစ်ခုလုံး မရပ်သွားအောင် ကူညီပေးပါတယ်။ |
| [Security](https://learn.microsoft.com/en-us/azure/well-architected/security/checklist) | Network level မှာ publisher နဲ့ subscriber ကို ခွဲခြားထားနိုင်တဲ့အတွက် security ပိုကောင်းစေပါတယ်။ |
| [Cost Optimization](https://learn.microsoft.com/en-us/azure/well-architected/cost-optimization/checklist) | Event-driven ဖြစ်တဲ့အတွက် အမြဲတမ်း run နေစရာမလိုဘဲ အလုပ်ရှိမှ run တဲ့ (Consumption-based) စနစ်တွေနဲ့ တွဲသုံးရင် စရိတ်သက်သာပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | ပို့တဲ့သူက response ကို စောင့်စရာမလိုဘဲ သူ့အလုပ်သူ ဆက်လုပ်နိုင်တဲ့အတွက် system responsiveness ကို မြှင့်တင်ပေးပါတယ်။ |

### Related Resources
*   [Event-driven architecture style](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/event-driven)
*   [Competing Consumers pattern](competing-consumers-pattern.md)
*   [Claim-Check pattern](claim-check-pattern.md)

အချုပ်ပြောရရင် Publisher-Subscriber Pattern ဆိုတာ ခေတ်မီ Cloud applications တွေမှာ components တွေကို လွတ်လပ်စွာနဲ့ အတိုင်းအတာမရှိ scale လုပ်နိုင်အောင် ဖန်တီးပေးတဲ့ အလွန်အစွမ်းထက်တဲ့ architecture တစ်ခု ဖြစ်ပါတယ်။
