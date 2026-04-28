# Ambassador Pattern

မင်္ဂလာပါ! အခုပြောပြပေးမှာကတော့ **Ambassador Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို ရိုးရိုးရှင်းရှင်း ပြောရရင်တော့ ကျွန်တော်တို့ရဲ့ service ဒါမှမဟုတ် application ကိုယ်စား network requests တွေကို ကိုယ်စား တာဝန်ယူ ဆောင်ရွက်ပေးမယ့် helper service တစ်ခု ထားရှိတာပါ။ အလွယ်မှတ်ချင်ရင်တော့ ကိုယ့် application ဘေးမှာ ကပ်နေတဲ့ "ကိုယ်စားလှယ်" (Ambassador) ဒါမှမဟုတ် out-of-process proxy လို့ မြင်ကြည့်လို့ ရပါတယ်။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Cloud ပေါ်မှာ system တွေ တည်ဆောက်တဲ့အခါ [circuit breaking](circuit-breaker-pattern.md) တို့၊ routing တို့၊ monitoring တို့နဲ့ network ဆိုင်ရာ configuration တွေက အရမ်းအရေးကြီးပါတယ်။ ဒါပေမဲ့ အရင်ကတည်းက ရှိနေတဲ့ system အဟောင်းကြီးတွေ (Legacy applications) မှာဆိုရင် ဒီလို features တွေ ထည့်ဖို့က code တွေ အများကြီး လိုက်ပြင်ရမှာဖြစ်လို့ မဖြစ်နိုင်သလောက် ခက်ခဲတတ်ပါတယ်။

နောက်ပြီး network calls တွေမှာ authentication တို့ authorization တို့အတွက် configuration တွေက ရှုပ်ထွေးနိုင်ပါတယ်။ အကယ်၍ ကျွန်တော်တို့မှာ language မျိုးစုံ၊ framework မျိုးစုံနဲ့ ရေးထားတဲ့ application တွေ ရှိနေရင် service တစ်ခုချင်းစီအတွက် အဲဒီ connectivity ကိစ္စတွေကို လိုက်ပြင်နေရတာက အချိန်ကုန်သလို၊ application code ထဲမှာ သွားရောနေတာကလည်း မကောင်းပါဘူး။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် application ရဲ့ အပြင်ဘက်မှာ သီးခြား process တစ်ခုအနေနဲ့ proxy တစ်ခု ခံထားလိုက်တာပါ။ အဲဒီ proxy က application နဲ့ service အပြင်ဘက်က တခြားအရာတွေကြားမှာ ကြားခံအဖြစ် အလုပ်လုပ်ပေးပါလိမ့်မယ်။

![Diagram of the ambassador pattern.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/ambassador.png)

ဒီ Ambassador service က application နဲ့ host environment တစ်ခုတည်းမှာပဲ ရှိနေရပါမယ်။ ဒါမှသာ network latency နည်းမှာ ဖြစ်သလို၊ performance ကို စောင့်ကြည့်တဲ့အခါမှာလည်း ပိုပြီး တိကျမှာပါ။ ဒီနည်းလမ်းကို သုံးခြင်းအားဖြင့်:
*   Security, networking ဒါမှမဟုတ် authentication ပိုင်းတွေကို application code နဲ့ မရောဘဲ သီးခြား team တွေက စီမံခန့်ခွဲနိုင်သွားမယ်။
*   Application ကို မထိခိုက်ဘဲ Ambassador ကိုပဲ လိုအပ်သလို update လုပ်လို့ ရသွားမယ်။
*   Container သုံးတဲ့အခါမှာတော့ ဒါကို [Sidecar pattern](sidecar-pattern.md) အနေနဲ့ application container ဘေးမှာ တွဲပြီး run တာ အကောင်းဆုံးပါပဲ။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Latency:** Proxy တစ်ဆင့် ခံလိုက်တဲ့အတွက် network ခေါ်ယူမှုမှာ အချိန်အနည်းငယ် ပိုကြာနိုင်ပါတယ်။ ဒါကို ကိုယ့် application ရဲ့ လိုအပ်ချက်နဲ့ ကိုက်ညီရဲ့လားဆိုတာ ထည့်စဉ်းစားရပါမယ်။
*   **Generalized Features:** Ambassador ကနေ retry တွေ လုပ်ပေးမယ်ဆိုရင် ကိုယ့်ရဲ့ operation တွေက idempotent (ဘယ်နှစ်ခါပဲ လုပ်လုပ် ရလဒ်မပြောင်းတာ) ဖြစ်ဖို့ လိုပါတယ်။ မဟုတ်ရင် error တက်တဲ့အခါ နောက်တစ်ခါ ပြန်ကြိုးစားရင်း data တွေ မှားယွင်းသွားနိုင်ပါတယ်။
*   **Context Passing:** Application နဲ့ proxy ကြားမှာ context တွေ (ဥပမာ - HTTP headers) ဘယ်လို အပြန်အလှန် ပို့မလဲဆိုတာ စဉ်းစားထားရပါမယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Language ပေါင်းစုံ၊ framework ပေါင်းစုံနဲ့ ရေးထားတဲ့ applications တွေအတွက် တူညီတဲ့ connectivity features (monitoring, security, etc.) တွေ လိုချင်တဲ့အခါ။
*   Infrastructure ပိုင်းဆိုင်ရာ connectivity ကိစ္စတွေကို သီးခြား specialized team တွေဆီ လွှဲပေးချင်တဲ့အခါ။
*   Legacy application တွေကို code မပြင်ဘဲ cloud ပေါ်မှာ အဆင်ပြေပြေ အလုပ်လုပ်နိုင်အောင် connectivity တွေ ဖြည့်ပေးချင်တဲ့အခါ။

### ဘယ်အချိန်မှာ မသုံးသင့်ဘူးလဲ?

*   Network latency က အရမ်းအရေးကြီးတဲ့ application မျိုးတွေမှာ (Proxy ကြောင့် တက်လာမယ့် latency ကို လက်မခံနိုင်တဲ့အခါ)။
*   Application က language တစ်ခုတည်းနဲ့ပဲ ရေးထားတာမျိုးဆိုရင် client library တစ်ခုအနေနဲ့ package ထုတ်ပေးထားလိုက်တာက ပိုကောင်းပါတယ်။
*   Connectivity features တွေက application code နဲ့ အရမ်းနက်နက်ရှိုင်းရှိုင်း ချိတ်ဆက်နေရမယ်ဆိုရင်တော့ ဒီ pattern က အဆင်မပြေနိုင်ပါဘူး။

### Workload Design

Ambassador pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | ဒီ pattern က connectivity feature တွေကို application code နဲ့ ခွဲထုတ်ထားတဲ့အတွက် standard တစ်ခုအနေနဲ့ စီမံရလွယ်ကူစေပြီး system ရဲ့ reliability ကို တက်လာစေပါတယ်။ |
| [Security](https://learn.microsoft.com/en-us/azure/well-architected/security/checklist) | Authentication နဲ့ network protection ကိစ္စတွေကို application code ထဲမှာ မလုပ်ဘဲ Ambassador မှာပဲ စုပြီး လုပ်ဆောင်နိုင်လို့ ပိုပြီး လုံခြုံစိတ်ချရပါတယ်။ |

### Example

အောက်က ပုံမှာဆိုရင် application က အဝေးက service တစ်ခုကို Ambassador proxy ကနေတစ်ဆင့် လှမ်းခေါ်နေတာကို မြင်ရမှာပါ။ Ambassador က routing လုပ်တာ၊ circuit breaking လုပ်တာနဲ့ logging မှတ်တာတွေကို အကုန်ကိုင်တွယ်ပေးသွားတာ ဖြစ်ပါတယ်။

![Example of the Ambassador pattern.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/ambassador-example.png)

### Related Resources
*   [Sidecar pattern](sidecar-pattern.md)
*   [Circuit Breaker pattern](circuit-breaker-pattern.md)
*   [Retry pattern](retry-pattern.md)

အချုပ်ပြောရရင်တော့ Ambassador Pattern က system ရဲ့ connectivity အပိုင်းကို application code နဲ့ သီးခြားစီ ခွဲထုတ်ပြီး စနစ်တကျ စီမံခန့်ခွဲချင်တဲ့အခါမှာ အရမ်းအသုံးဝင်တဲ့ pattern တစ်ခု ဖြစ်ပါတယ်။
