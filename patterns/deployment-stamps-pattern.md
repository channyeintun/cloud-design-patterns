# Deployment Stamps Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ user တွေ အရမ်းများလာတဲ့အခါ system တစ်ခုလုံးကို မိတ္တူပွားပြီး (Clone လုပ်ပြီး) scale လုပ်သွားတဲ့ **Deployment Stamps Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ဥပမာပေးရရင် "စာတိုက်တံဆိပ်တုံး (Stamp) တစ်ခုရှိရင် စက္ကူတွေအများကြီးပေါ်မှာ တူညီတဲ့တံဆိပ်တွေ ရိုက်နှိပ်လို့ရသလိုမျိုး၊ ကိုယ့်ရဲ့ application system တစ်ခုလုံးကို အစုံလိုက် မိတ္တူပွားပြီး နေရာအနှံ့မှာ ချထားတာ" မျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Cloud ပေါ်မှာ application တစ်ခုကို run တဲ့အခါ single instance ပဲ ထားမယ်ဆိုရင် အောက်ပါ အကန့်အသတ်တွေ ကြုံရနိုင်ပါတယ် -

*   **Scale Limits:** Service တစ်ခုချင်းစီမှာ သတ်မှတ်ထားတဲ့ connection limits သို့မဟုတ် resource limits တွေ ရှိပါတယ်။ ဒါတွေကို ကျော်သွားရင် server ကို ပိုကြီးအောင်လုပ်ဖို့ (Scale up) ခက်ခဲလာပါပြီ။
*   **Non-linear Cost:** Server ကို ပိုကြီးအောင် လုပ်လေလေ၊ ကုန်ကျစရိတ်က အဆမတန် များလာလေလေ ဖြစ်တတ်ပါတယ်။ အဲဒီအစား server အသေးလေးတွေ အများကြီးပွားတာ (Scale out) က ပိုပြီး တွက်ခြေကိုက်တတ်ပါတယ်။
*   **Separation of Customers:** တချို့ customer တွေက သူတို့ရဲ့ data တွေကို တခြားသူတွေနဲ့ မရောချင်တာမျိုး၊ သို့မဟုတ် သူတို့အတွက် သီးသန့် resources တွေ လိုချင်တာမျိုး ရှိတတ်ပါတယ်။
*   **Geographical Restrictions:** Latency နည်းဖို့အတွက် user နဲ့ နီးစပ်ရာ region တွေမှာ system ကို ခွဲပြီး ချထားဖို့ လိုအပ်ပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာတွေကို ဖြေရှင်းဖို့အတွက် resources တွေကို **Scale Units** (ဒါမှမဟုတ် **Stamps**) အဖြစ် အစုအဖွဲ့လိုက် စုစည်းပြီး မိတ္တူပွားလိုက်တာပါ။ Stamp တစ်ခုချင်းစီမှာ application အတွက် လိုအပ်တဲ့ components တွေ (Web, Database, Storage) အကုန်လုံး အစုံလိုက် ပါဝင်ပါတယ်။

![An example set of deployment stamps](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/deployment-stamp/deployment-stamp.png)

Stamp တစ်ခုချင်းစီက သီးခြားစီ အလုပ်လုပ်ကြပြီး user အစုအဖွဲ့ တစ်ခုစီကို တာဝန်ယူ ဖြေရှင်းပေးပါတယ်။ ဥပမာ - Stamp A က user ၁,၀၀၀ ကို ကိုင်တွယ်မယ်၊ user ပိုများလာရင် Stamp B ကို ထပ်ပွားပြီး နောက်ထပ် user ၁,၀၀၀ ကို လွှဲပေးတာမျိုးပေါ့။

### Deployment (ဘယ်လို ချထားမလဲ?)

ဒီ pattern ကို အောင်မြင်ဖို့ဆိုရင် **Infrastructure as Code (IaC)** (ဥပမာ - Bicep, Terraform, ARM Templates) တွေကို သုံးဖို့ အရမ်းအရေးကြီးပါတယ်။ ဘာလို့လဲဆိုတော့ တူညီတဲ့ stamp တွေကို ခဏခဏ ပွားရမှာဖြစ်လို့ လက်နဲ့လုပ်နေရင် မှားယွင်းမှုတွေ ရှိနိုင်ပါတယ်။ အလိုအလျောက် (Automation) လုပ်ခြင်းအားဖြင့် stamp တိုင်းက ပုံစံတူ ဖြစ်နေမှာ သေချာစေပါတယ်။

### Traffic Routing (User ကို ဘယ် stamp ဆီ ပို့မလဲ?)

Stamp တွေ အများကြီး ရှိလာတဲ့အခါ user ကို ဘယ် stamp ဆီ လမ်းကြောင်းပြမလဲဆိုတာ စဉ်းစားရပါမယ် -

1.  **DNS:** `unit1.myapi.com`, `unit2.myapi.com` စသဖြင့် stamp တစ်ခုချင်းစီအတွက် address သီးခြားပေးထားတာမျိုး။
2.  **Traffic Routing Service:** အရှေ့မှာ [Azure Front Door](https://learn.microsoft.com/en-us/azure/frontdoor/) သို့မဟုတ် API Gateway တစ်ခုခံပြီး user ရဲ့ location သို့မဟုတ် ID အပေါ် မူတည်ပြီး သက်ဆိုင်ရာ stamp ဆီ လမ်းကြောင်းလွှဲပေးတာမျိုး။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Cross-stamp Operations:** "Stamp အားလုံးမှာ စုစုပေါင်း user ဘယ်နှစ်ယောက်ရှိလဲ" ဆိုတဲ့ မေးခွန်းမျိုးကို ဖြေဖို့ ခက်သွားနိုင်ပါတယ်။ Stamp တိုင်းဆီက data တွေကို စုစည်းပြီး report ထုတ်ရမှာ ဖြစ်လို့ပါ။
*   **Cost:** အစုံလိုက် မိတ္တူပွားတာဖြစ်လို့ အခြေခံ ကုန်ကျစရိတ် (Base cost) က ပိုများနိုင်ပါတယ်။
*   **Moving between stamps:** User တစ်ယောက်ကို stamp တစ်ခုကနေ နောက်တစ်ခုဆီ ရွှေ့ဖို့ဆိုရင် data migration logic တွေ လိုအပ်လာလို့ ပိုရှုပ်ထွေးနိုင်ပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   System တစ်ခုကို linear scale လုပ်ချင်တဲ့အခါ။
*   Customer တွေကို သီးခြားစီ ခွဲပြီးထားဖို့ လိုအပ်တဲ့အခါ (SaaS applications တွေမှာ အသုံးများပါတယ်။)
*   Region ပေါင်းစုံမှာ တူညီတဲ့ system တွေကို ချထားချင်တဲ့အခါ။
*   Outage ဖြစ်တဲ့အခါ blast radius ကို လျှော့ချချင်တဲ့အခါ (Stamp တစ်ခုပျက်ရင် ကျန်တဲ့ stamp က user တွေ မထိခိုက်ပါဘူး။)

### Workload Design

Deployment Stamps pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Operational Excellence](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/checklist) | Immutable infrastructure နဲ့ IaC ကို အားပေးတဲ့အတွက် deployment လုပ်ငန်းစဉ်တွေကို ပိုပြီး စနစ်ကျစေပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | Capacity လိုအပ်ချက်ထက် ကျော်လွန်လာရင် stamp အသစ်တစ်ခု ထပ်ပွားပြီး scale out လုပ်နိုင်ပါတယ်။ |

### Related Resources
*   [Sharding pattern](sharding-pattern.md)
*   [Geode pattern](geode-pattern.md)
*   [Gateway Routing pattern](gateway-routing-pattern.md)

အချုပ်ပြောရရင် Deployment Stamps Pattern ဆိုတာ system ကို အပိုင်းလိုက် (Units) မိတ္တူပွားပြီး scale လုပ်ခြင်းအားဖြင့် ပိုမိုကြီးမားတဲ့ user ပမာဏကို စိတ်ချလက်ချ ကိုင်တွယ်နိုင်စေတဲ့ နည်းလမ်းကောင်းတစ်ခု ဖြစ်ပါတယ်။
