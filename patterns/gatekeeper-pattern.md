# Gatekeeper Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ application နဲ့ service တွေကို တိုက်ရိုက် မထိတွေ့နိုင်အောင် အရှေ့မှာ လုံခြုံရေးဂိတ်တစ်ခုအနေနဲ့ ခံထားပေးတဲ့ **Gatekeeper Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ဥပမာပေးရရင် "အရေးကြီးတဲ့ ပုဂ္ဂိုလ်တစ်ယောက်ဆီကို လူတိုင်း တိုက်ရိုက်သွားတွေ့လို့မရဘဲ အရှေ့က လုံခြုံရေးဂိတ် (Gatekeeper) မှာ အရင် စစ်ဆေးခံရပြီး၊ စိတ်ချရပြီဆိုမှ ပေးတွေ့တဲ့" ပုံစံမျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Cloud services တွေမှာ ကျွန်တော်တို့က API endpoints တွေကို အပြင်ကို ဖွင့်ပေးထားရပါတယ်။ အဲဒီ API code ထဲမှာ authentication, authorization နဲ့ parameter validation တွေတင်မကဘဲ storage keys တွေ၊ database connection strings တွေပါ ပါဝင်နေတတ်ပါတယ်။

အကယ်၍ malicious user (တိုက်ခိုက်သူ) က အဲဒီ application environment ထဲကို တစ်နည်းနည်းနဲ့ ထိုးဖောက်ဝင်ရောက်နိုင်သွားရင် -
*   Application ရဲ့ storage keys တွေနဲ့ sensitive information တွေကို အကုန်ရသွားနိုင်ပါတယ်။
*   Application ကနေတစ်ဆင့် တခြားသော services တွေကိုပါ လိုက်ပြီး တိုက်ခိုက်လို့ ရသွားပါမယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် public endpoints တွေကို ကိုင်တွယ်တဲ့ အပိုင်းနဲ့ အဓိက အလုပ်လုပ်တဲ့ (processing) အပိုင်းကို သီးခြားစီ ခွဲထုတ်လိုက်တာပါ။ အရှေ့ကနေ requests တွေကို လက်ခံပြီး စစ်ဆေးပေးမယ့် layer ကို **Gatekeeper** လို့ ခေါ်ပါတယ်။

![High-level overview of this pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/gatekeeper-diagram.png)

Gatekeeper ရဲ့ အဓိက တာဝန်တွေကတော့ -
1.  **Controlled Validation:** ရောက်လာသမျှ requests တွေကို သေချာစစ်ဆေး (Sanitize) ပြီး မမှန်ကန်ရင် ချက်ချင်း ပယ်ချပါတယ်။
2.  **Limited Risk:** Gatekeeper မှာ application ရဲ့ အရေးကြီးတဲ့ storage keys တွေ သို့မဟုတ် credentials တွေ မရှိပါဘူး။ ဒါကြောင့် gatekeeper ထိုးဖောက်ခံရရင်တောင် တိုက်ခိုက်သူက application ရဲ့ data အစစ်အမှန်တွေကို ရမှာ မဟုတ်ပါဘူး။
3.  **Appropriate Security:** Gatekeeper ကို အခွင့်အရေး အနည်းဆုံး (Limited privilege mode) နဲ့ run ထားပြီး၊ အနောက်က processing service (Trusted host) ကိုမှ လိုအပ်တဲ့ အခွင့်အရေးတွေ ပေးထားတာ ဖြစ်ပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Internal Endpoints:** အနောက်က Trusted hosts တွေဆီကို gatekeeper ကပဲ သွားလို့ရအောင် internal သို့မဟုတ် protected endpoints တွေပဲ ထားရှိရပါမယ်။ အပြင်ကနေ တိုက်ရိုက်သွားလို့ မရရပါဘူး။
*   **Pure Validation:** Gatekeeper က request တွေကို စစ်ဆေးပေးဖို့ပဲ ဖြစ်ပါတယ်။ Application logic တွေ၊ data process လုပ်တာတွေကို gatekeeper မှာ မလုပ်သင့်ပါဘူး။
*   **Performance:** Layer တစ်ခု ပိုခံထားတဲ့အတွက် requests တွေက ပိုပြီး အချိန်ကြာသွားနိုင်တာ (Latency) ကို ထည့်သွင်းစဉ်းစားရပါမယ်။
*   **Single Point of Failure:** Gatekeeper သာ ပျက်သွားရင် application တစ်ခုလုံးကို သုံးလို့ရမှာ မဟုတ်တော့ပါဘူး။ ဒါကြောင့် gatekeeper ကို instances အများကြီးထားပြီး high availability ဖြစ်အောင် လုပ်ထားရပါမယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   အရမ်းကို sensitive ဖြစ်တဲ့ data တွေကို ကိုင်တွယ်ရတဲ့ application တွေမှာ။
*   တိုက်ခိုက်ခံရနိုင်ခြေ အရမ်းများတဲ့ (High degree of protection လိုအပ်တဲ့) services တွေမှာ။
*   Request validation အပိုင်းကို သီးခြားစီ ခွဲထုတ်ပြီး တစ်နေရာတည်းကနေ စီမံခန့်ခွဲချင်တဲ့အခါ။

### Workload Design

Gatekeeper pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Security](https://learn.microsoft.com/en-us/azure/well-architected/security/checklist) | Web application firewalls, bot detection နဲ့ request manipulation တွေကို တစ်နေရာတည်းမှာ စုစည်းပြီး လုပ်ဆောင်နိုင်တဲ့အတွက် လုံခြုံရေးကို ပိုမို အားကောင်းစေပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | Throttling လိုမျိုး state တွေကို node တိုင်းမှာ လိုက်စစ်မယ့်အစား gateway level မှာတင် အပြီးလုပ်ဆောင်နိုင်တဲ့အတွက် ပိုမို ထိရောက်ပါတယ်။ |

### Example

Cloud ပေါ်မှာဆိုရင် Gatekeeper role ကို သီးခြား VM သို့မဟုတ် Container အနေနဲ့ run ပြီး၊ အနောက်က processing unit နဲ့ကို internal network သို့မဟုတ် queue ကနေတစ်ဆင့် ချိတ်ဆက်ထားတဲ့ ပုံစံမျိုးနဲ့ implement လုပ်နိုင်ပါတယ်။

![An example of the pattern using Cloud Services web and worker roles](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/gatekeeper-endpoint.png)

### Related Resources
*   [Valet Key pattern](valet-key-pattern.md)
*   [Gateway Routing pattern](gateway-routing-pattern.md)

အချုပ်ပြောရရင် Gatekeeper Pattern ဆိုတာ application ရဲ့ အရေးကြီးတဲ့ အစိတ်အပိုင်းတွေကို အကာအကွယ်ပေးဖို့အတွက် "အရှေ့မှာ ခိုင်မာတဲ့ လုံခြုံရေးတံတိုင်းတစ်ခု ခံထားပေးခြင်း" အားဖြင့် system တစ်ခုလုံးကို ပိုမို လုံခြုံစိတ်ချရအောင် လုပ်ဆောင်ပေးတဲ့ နည်းလမ်းကောင်းတစ်ခု ဖြစ်ပါတယ်။
