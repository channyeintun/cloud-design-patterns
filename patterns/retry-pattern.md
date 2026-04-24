# Retry Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ cloud ပေါ်မှာ အလုပ်လုပ်တဲ့အခါ ခေတ္တခဏဖြစ်ပေါ်တတ်တဲ့ error တွေ (Transient faults) ကို system ကနေ အလိုအလျောက် ပြန်လည် ကြိုးစားလုပ်ဆောင်ပေးတဲ့ **Retry Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ပြောရရင်တော့ "ဖုန်းဆက်တဲ့အခါ လိုင်းမအားလို့ဖြစ်ဖြစ်၊ တစ်ဖက်က မကိုင်လို့ဖြစ်ဖြစ် ဖုန်းကျသွားရင်၊ ခဏနေမှ နောက်တစ်ခါ ပြန်ခေါ် (Retry) ကြည့်သလိုမျိုး" ပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Cloud environment မှာ application တွေက တခြား services တွေနဲ့ network ကနေတဆင့် ချိတ်ဆက်နေရပါတယ်။ ဒီလို ချိတ်ဆက်တဲ့အခါ အောက်ပါ ခေတ္တခဏ ပြဿနာလေးတွေ ကြုံရတတ်ပါတယ် -
*   **Momentary Loss of Connectivity:** Network လိုင်း ခဏလေး ပြတ်သွားတာမျိုး။
*   **Service Busy:** တစ်ဖက်က service မှာ requests တွေ အရမ်းများနေလို့ ခေတ္တခဏ အလုပ်မလုပ်နိုင်တာမျိုး (Throttling)။
*   **Timeouts:** Network နှေးနေလို့ သတ်မှတ်ထားတဲ့ အချိန်အတွင်း အဖြေပြန်မရတာမျိုး။

ဒီပြဿနာတွေက အမြဲတမ်း ပျက်နေတာ မဟုတ်ဘဲ ခဏနေရင် သူ့အလိုလို ပြန်ကောင်းသွားမယ့် အရာတွေ ဖြစ်ပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် request တစ်ခု ပျက်စီးသွားတဲ့အခါ application က အရှုံးမပေးဘဲ သတ်မှတ်ထားတဲ့ ပုံစံတစ်ခုအတိုင်း ပြန်လည် ကြိုးစားရပါမယ်။

![Diagram of invoking an operation in a hosted service using the Retry pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/retry-pattern.png)

Retry လုပ်တဲ့အခါ အဓိက နည်းဗျူဟာ ၃ မျိုး ရှိပါတယ် -
1.  **Cancel:** Error က ခေတ္တခဏ မဟုတ်ဘဲ အမြဲတမ်း ဖြစ်နေမယ့် အရာ (ဥပမာ - မှားယွင်းတဲ့ password နဲ့ login ဝင်တာ) ဆိုရင်တော့ ထပ်မကြိုးစားဘဲ ချက်ချင်း ရပ်လိုက်ရပါမယ်။
2.  **Retry Immediately:** Error က အရမ်း ဖြစ်တောင့်ဖြစ်ခဲ (ဥပမာ - network packet တစ်ခု လမ်းမှာ ပျက်စီးသွားတာ) ဆိုရင်တော့ ချက်ချင်း နောက်တစ်ကြိမ် ပြန်ပို့ကြည့်တာမျိုးပါ။
3.  **Retry After Delay:** ဒါကတော့ အသုံးအများဆုံးပါ။ Network သို့မဟုတ် service က ပြန်ကောင်းလာဖို့ အချိန်အနည်းငယ် ပေးရတဲ့အတွက် ခဏစောင့်ပြီးမှ ပြန်ကြိုးစားတာပါ။ စောင့်တဲ့အချိန်ကို တဖြည်းဖြည်း တိုးသွားတာမျိုး (Incremental သို့မဟုတ် Exponential Backoff) လုပ်သင့်ပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Impact on Performance:** Retry ခဏခဏ လုပ်နေရင် application ရဲ့ performance ကို ထိခိုက်နိုင်ပါတယ်။ အရေးမကြီးတဲ့ အလုပ်တွေအတွက်ဆိုရင် အများကြီး ထပ်မကြိုးစားဘဲ မြန်မြန် အရှုံးပေးတာ (Fail fast) က ပိုကောင်းပါတယ်။
*   **Idempotency:** ဒါက အရမ်းအရေးကြီးပါတယ်။ အလုပ်တစ်ခုကို နှစ်ခါလုပ်မိရင် system မှာ ပြဿနာ မရှိရပါဘူး။ ဥပမာ - Customer ဆီက ပိုက်ဆံဖြတ်တဲ့ service ကို retry လုပ်မိလို့ နှစ်ခါ ဖြတ်မိသွားတာမျိုး မဖြစ်ရပါဘူး။
*   **Circuit Breaker:** Error က ခေတ္တခဏ မဟုတ်ဘဲ အကြာကြီး ဖြစ်နေမယ်ဆိုရင် retry တွေပဲ ဆက်လုပ်နေတာက backend service ကို ပိုပြီး ဝန်ပိစေပါတယ်။ ဒီလို အခြေအနေမျိုးမှာ [Circuit Breaker pattern](circuit-breaker-pattern.md) နဲ့ တွဲသုံးရပါမယ်။
*   **Logging:** ပထမဆုံး အကြိမ်တွေမှာ ပျက်တာကို သတင်းအချက်အလက် (Informational) အနေနဲ့ပဲ မှတ်ထားပြီး၊ နောက်ဆုံးအကြိမ်အထိ ထပ်ခါထပ်ခါ ပျက်မှသာ အမှား (Actual error) အနေနဲ့ log မှတ်သင့်ပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Remote service တွေ၊ database တွေနဲ့ ချိတ်ဆက် အလုပ်လုပ်တဲ့အခါ။
*   Error က ခေတ္တခဏပဲ ဖြစ်မှာ သေချာတဲ့အခါ။

### Workload Design

Retry pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | ခေတ္တခဏ ဖြစ်ပေါ်တတ်တဲ့ error တွေကို application ကိုယ်တိုင်က ကျော်လွှားနိုင်အောင် လုပ်ဆောင်ပေးတဲ့အတွက် system ရဲ့ စိတ်ချရမှုကို အများကြီး မြှင့်တင်ပေးပါတယ်။ |

### Tools and Frameworks

ကိုယ်တိုင် code တွေ လိုက်ရေးနေမယ့်အစား နာမည်ကြီး libraries တွေကို သုံးနိုင်ပါတယ် -
*   **.NET:** [Polly](https://www.pollydocs.org/)
*   **Java:** [Resilience4j](https://resilience4j.readme.io/)
*   **Azure SDKs:** Azure ရဲ့ SDK အတော်များများမှာ built-in retry logic တွေ ပါဝင်ပြီးသား ဖြစ်ပါတယ်။

### Related Resources
*   [Circuit Breaker pattern](circuit-breaker-pattern.md)
*   [Throttling pattern](throttling-pattern.md)

အချုပ်ပြောရရင် Retry Pattern ဆိုတာ cloud ပေါ်က မငြိမ်မသက်ဖြစ်တတ်တဲ့ network အခြေအနေတွေကြားမှာ application တစ်ခုက အောင်မြင်စွာနဲ့ အမြဲတမ်း အလုပ်လုပ်နိုင်အောင် ကူညီပေးတဲ့ မရှိမဖြစ် pattern တစ်ခု ဖြစ်ပါတယ်။
