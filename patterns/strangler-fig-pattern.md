# Strangler Fig Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ ဟောင်းနွမ်းနေတဲ့ system ကြီးတစ်ခု (Legacy system) ကို အသစ်တစ်ခုနဲ့ တစ်ခါတည်း အကုန်လဲလိုက်တာမျိုး မဟုတ်ဘဲ၊ အစိတ်အပိုင်းလေးတွေ တစ်ခုချင်းစီကို တဖြည်းဖြည်းချင်း အစားထိုးသွားတဲ့ **Strangler Fig Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ဥပမာပေးရရင် "နွယ်ပင်တစ်မျိုးက သစ်ပင်ကြီးတစ်ပင်ကို အောက်ခြေကနေ စပြီး ရစ်ပတ်တက်သွားရင်း၊ တဖြည်းဖြည်းနဲ့ သစ်ပင်ကြီးရဲ့ နေရာမှာ အဲဒီနွယ်ပင်ကပဲ အစားထိုး နေရာယူသွားသလိုမျိုး" ပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

ကျွန်တော်တို့မှာ ကြာမြင့်နေပြီဖြစ်တဲ့ system အဟောင်းကြီးတွေ ရှိတတ်ပါတယ်။ ဒီ system တွေက -
*   **Obsolete Technology:** နည်းပညာတွေက ဟောင်းနေပြီဖြစ်လို့ ထိန်းသိမ်းရခက်ပါတယ်။
*   **High Complexity:** Feature တွေ အများကြီး ထပ်တိုးထားရင်းနဲ့ code တွေက အရမ်းရှုပ်ထွေးနေပါတယ်။
*   **High Risk:** System တစ်ခုလုံးကို အသစ်နဲ့ တစ်ခါတည်း အကုန်လဲပစ်ဖို့ (Big Bang replacement) က အရမ်းကို အန္တရာယ်များပြီး ကျရှုံးနိုင်ခြေ မြင့်မားပါတယ်။

ဒါပေမဲ့ system အဟောင်းကိုလည်း လုံးဝ ရပ်ပစ်လို့ မရသေးပါဘူး။ User တွေက သုံးနေတုန်း ဖြစ်ပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် system အသစ်ကို ဘေးကနေ စပြီး တည်ဆောက်ပါတယ်။ ပြီးရင် feature တစ်ခုချင်းစီကို အဟောင်းထဲကနေ အသစ်ထဲကို တဖြည်းဖြည်း ရွှေ့ပါတယ်။

![Diagram of the Strangler Fig pattern.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/strangler.png)

အလုပ်လုပ်ပုံ အဆင့်ဆင့် -
1.  **Façade (Proxy):** အရှေ့မှာ မျက်နှာစာ (Proxy) တစ်ခု ခံလိုက်ပါတယ်။ User တွေက ဒီ proxy ဆီကိုပဲ request လာပို့ပါတယ်။
2.  **Routing:** Proxy ကနေပြီးတော့ "ဒီ feature က အသစ်ထဲမှာ ရှိနေပြီလား? ရှိရင် အသစ်ဆီကို ပို့မယ်၊ မရှိသေးရင် အဟောင်းဆီကိုပဲ ပို့မယ်" ဆိုပြီး လမ်းကြောင်းခွဲပေးပါတယ်။
3.  **Incremental Migration:** Feature တွေကို တစ်ခုပြီးတစ်ခု အသစ်ထဲမှာ ပြန်ရေးပြီး ရွှေ့သွားပါတယ်။
4.  **Decommission:** အလုပ်တွေ အားလုံး အသစ်ထဲမှာ ပြီးသွားပြီဆိုမှ system အဟောင်းကြီးကို လုံးဝ ပိတ်ပစ်လိုက်တာပါ။

### Advantages (အားသာချက်များ)

*   **Risk Mitigation:** အမှားအယွင်းဖြစ်ရင် feature တစ်ခုချင်းစီမှာပဲ ဖြစ်တဲ့အတွက် system တစ်ခုလုံးကို မထိခိုက်ပါဘူး။
*   **Continuous Value:** System အသစ် ပြီးအောင် အကြာကြီး စောင့်စရာမလိုဘဲ၊ ပြီးသမျှ feature လေးတွေကို user တွေက ချက်ချင်း သုံးနိုင်ပါတယ်။
*   **Paced Migration:** အဖွဲ့အစည်းရဲ့ အခြေအနေ၊ ဘတ်ဂျက်နဲ့ ကျွမ်းကျင်မှုအပေါ် မူတည်ပြီး အေးအေးဆေးဆေး တစ်ဆင့်ချင်းစီ လုပ်ဆောင်နိုင်ပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Data Sharing:** System အဟောင်းနဲ့ အသစ်က database တစ်ခုတည်းကို သုံးနေရတာမျိုး သို့မဟုတ် data တွေကို ပြိုင်တူ update လုပ်နေရတာမျိုး ရှိနိုင်ပါတယ်။ ဒါကို သေချာ ကိုင်တွယ်ဖို့ လိုပါတယ်။
*   **Façade Management:** Proxy (သို့မဟုတ် API Gateway) က bottleneck (ဝန်ပိတဲ့နေရာ) မဖြစ်အောင် သတိထားရပါမယ်။
*   **Long-term Commitment:** ဒီလုပ်ငန်းစဉ်က လနဲ့ချီ၊ နှစ်နဲ့ချီ ကြာနိုင်ပါတယ်။ တစ်ဝက်တစ်ပျက်နဲ့ ရပ်သွားရင် system နှစ်ခုကို ထိန်းသိမ်းရတဲ့ ဝန်ထုပ်ဝန်ပိုး ဖြစ်သွားနိုင်ပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   ရှုပ်ထွေးပြီး ကြီးမားတဲ့ backend application တွေကို အသစ်ပြောင်းလဲချင်တဲ့အခါ။
*   System အဟောင်းကို လုံးဝ ရပ်ပစ်လို့ မရသေးတဲ့ အခြေအနေမျိုးမှာ။

### Workload Design

Strangler Fig pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | တစ်ဆင့်ချင်းစီ ပြောင်းလဲတဲ့အတွက် အကြီးစား system error တွေ ဖြစ်ပေါ်နိုင်ခြေကို လျှော့ချပေးပါတယ်။ |
| [Cost Optimization](https://learn.microsoft.com/en-us/azure/well-architected/cost-optimization/checklist) | အကျိုးအမြတ် အများဆုံးပေးနိုင်မယ့် (High-ROI) အစိတ်အပိုင်းတွေကို အရင်ဆုံး ဦးစားပေး အစားထိုးနိုင်ပါတယ်။ |
| [Operational Excellence](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/checklist) | Continuous improvement ကို အားပေးတဲ့အတွက် system အရည်အသွေးကို တဖြည်းဖြည်း မြှင့်တင်ပေးနိုင်ပါတယ်။ |

### Example (Database Migration)

Database ကို ပြောင်းတဲ့အခါ ETL (Extract, Transform, Load) လုပ်ငန်းစဉ်နဲ့ data တွေကို အသစ်ထဲ ရွှေ့မယ်၊ ပြီးရင် application က အဟောင်းရော အသစ်ရောကို ပြိုင်တူရေး (Shadow write) လုပ်မယ်၊ ပြီးမှ အသစ်ဆီကနေပဲ ဖတ်ခိုင်းတာမျိုး လုပ်ဆောင်နိုင်ပါတယ်။

![Diagram of the Strangler Fig pattern applied to a database.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/strangler-fig-database.png)

### Related Resources
*   [API Gateway pattern](gateway-routing-pattern.md)
*   [Messaging Bridge pattern](messaging-bridge-pattern.md)

အချုပ်ပြောရရင် Strangler Fig Pattern ဆိုတာ ရှေးဟောင်း system ကြီးတွေကို ခေတ်မီ system အဖြစ် ပြောင်းလဲတဲ့နေရာမှာ အန္တရာယ်အနည်းဆုံးနဲ့ အထိရောက်ဆုံး နည်းဗျူဟာတစ်ခု ဖြစ်ပါတယ်။
