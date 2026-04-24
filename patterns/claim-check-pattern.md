# Claim-Check Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ message အကြီးကြီးတွေကို system ထဲမှာ သယ်ယူပို့ဆောင်တဲ့အခါ message bus တွေ ဝန်မပိသွားအောင် လုပ်ဆောင်ပေးတဲ့ **Claim-Check Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ဥပမာပေးရရင် "ဈေးဝယ်စင်တာတွေမှာ အိတ်အကြီးကြီးတွေကို အပ်နှံတဲ့အခါ အိတ်ကြီးကို သယ်မသွားတော့ဘဲ အိတ်အပ်နှံလွှာ (Token) လေးပဲ ယူသွားတဲ့" ပုံစံမျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

ကျွန်တော်တို့ Messaging system (ဥပမာ - Service Bus, RabbitMQ) တွေ သုံးတဲ့အခါ သူတို့က message အသေးလေးတွေကို အများကြီး ပို့ဖို့အတွက်ပဲ အဓိက optimized လုပ်ထားတာပါ။ Message အကြီးကြီးတွေ (ဥပမာ - High-resolution images သို့မဟုတ် PDF files တွေ) ကို ပို့မယ်ဆိုရင်:
*   Messaging system က သတ်မှတ်ထားတဲ့ size limit ကို ကျော်သွားနိုင်ပါတယ်။
*   System တစ်ခုလုံးရဲ့ performance ကို သိသိသာသာ နှေးကွေးသွားစေပါတယ်။
*   Messaging system ထဲမှာ data တွေ အများကြီး သိမ်းထားရတဲ့အတွက် ကုန်ကျစရိတ်လည်း ပိုများလာနိုင်ပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် **Claim-Check Pattern** ကို သုံးပါတယ်။ အလုပ်လုပ်ပုံ အဆင့်ဆင့်ကတော့ အခုလိုပါ -

![Diagram of the Claim-Check pattern.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/claim-check-diagram.svg)

1.  ပို့ချင်တဲ့ data အကြီးကြီး (Payload) ကို အပြင်က သီးခြား data store တစ်ခု (ဥပမာ - Azure Blob Storage) မှာ သွားသိမ်းလိုက်ပါတယ်။
2.  သိမ်းလိုက်တဲ့နေရာကနေ unique ဖြစ်တဲ့ token သို့မဟုတ် key (ဒါကို **Claim Check** လို့ ခေါ်ပါတယ်) တစ်ခု ပြန်ရပါမယ်။
3.  Messaging system ထဲကိုတော့ payload အစစ်ကို မပို့တော့ဘဲ အဲဒီ Claim Check (token) လေးကိုပဲ ပို့လိုက်ပါတယ်။
4.  Receiver က အဲဒီ token လေးကို လက်ခံရရှိတဲ့အခါမှ အပြင်က data store ဆီ သွားပြီး token လေးပြကာ data အစစ်ကို ထုတ်ယူ (Retrieve) လိုက်ပါတယ်။

ဒီနည်းအားဖြင့် messaging system ထဲမှာ message အသေးလေးတွေပဲ သွားနေမှာဖြစ်လို့ system က ပိုမြန်ပြီး ပိုတည်ငြိမ်လာပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Cleanup:** Receiver က data ကို ထုတ်ယူပြီးသွားရင် အပြင်က storage ထဲမှာ ကျန်နေခဲ့တဲ့ data အကြီးကြီးကို ပြန်ဖျက်ဖို့ (Delete) လိုအပ်ပါတယ်။ ဒါကို ချက်ချင်းဖျက်မလား (Synchronous) သို့မဟုတ် သီးခြား process တစ်ခုနဲ့ ခဏနေမှ ဖျက်မလား (Asynchronous) ဆိုတာ စဉ်းစားရပါမယ်။
*   **Conditional Implementation:** Message အားလုံးကို storage ထဲ ထည့်နေရင်လည်း latency တက်နိုင်ပါတယ်။ ဒါကြောင့် message က သတ်မှတ်ထားတဲ့ size (ဥပမာ - 1MB) ထက် ကျော်မှသာ Claim-Check pattern ကို သုံးပြီး၊ အသေးလေးတွေဆိုရင်တော့ တိုက်ရိုက်ပို့တာမျိုး လုပ်သင့်ပါတယ်။
*   **Security:** Storage ထဲက data ကို token ရှိသူပဲ ယူလို့ရအောင် အပြင်က storage မှာ security ကောင်းကောင်း ထားရှိဖို့ လိုအပ်ပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Messaging system ရဲ့ size limit ထက် ကျော်လွန်တဲ့ message တွေ ပို့ဖို့ လိုအပ်တဲ့အခါ။
*   Message အကြီးကြီးတွေကြောင့် messaging system ရဲ့ performance ကျဆင်းနေတဲ့အခါ။
*   Sensitive ဖြစ်တဲ့ data တွေကို messaging system ထဲမှာ မပြချင်တဲ့အခါ (Storage ထဲမှာပဲ သိမ်းထားပြီး token နဲ့ပဲ ခေါ်သုံးတာက ပိုလုံခြုံနိုင်ပါတယ်)။

### ဘယ်အချိန်မှာ မသုံးသင့်ဘူးလဲ?

*   Message တွေက အမြဲတမ်း သေးငယ်နေတဲ့အခါ။
*   Storage ကုန်ကျစရိတ်နဲ့ latency က ပိုပြီး အရေးကြီးနေတဲ့ အခြေအနေမျိုးတွေမှာ။

### Workload Design

Claim-Check pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Cost Optimization](https://learn.microsoft.com/en-us/azure/well-architected/cost-optimization/checklist) | Message အကြီးကြီးတွေကို စျေးကြီးတဲ့ messaging system မှာ သိမ်းမယ့်အစား စျေးသက်သာတဲ့ blob storage မှာ သိမ်းနိုင်တဲ့အတွက် ကုန်ကျစရိတ်ကို လျှော့ချနိုင်ပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | Messaging system ပေါ်မှာ ဝန်ပိမှုကို လျှော့ချပေးနိုင်ပြီး throughput ကို မြင့်တက်စေပါတယ်။ |

### Example

Azure မှာဆိုရင် [Azure Blob Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction) ကို payload သိမ်းဖို့ သုံးပြီး၊ [Azure Service Bus](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-messaging-overview) သို့မဟုတ် [Event Grid](https://learn.microsoft.com/en-us/azure/event-grid/overview) ကို Claim Check ပို့ဖို့အတွက် သုံးနိုင်ပါတယ်။

### Related Resources
*   [Asynchronous Request-Reply pattern](asynchronous-request-reply-pattern.md)
*   [Valet Key pattern](valet-key-pattern.md)

အချုပ်ပြောရရင် Claim-Check Pattern ဆိုတာ system ထဲမှာ data ဝန်ပိမှု မဖြစ်အောင် "ပစ္စည်းအစစ်ကို မသယ်ဘဲ လက်မှတ်နဲ့ပဲ လှဲလှယ်တဲ့" အရမ်းထိရောက်တဲ့ နည်းလမ်းတစ်ခု ဖြစ်ပါတယ်။
