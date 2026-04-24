# Backends for Frontends (BFF) Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ မတူညီတဲ့ user interface တွေ (ဥပမာ - Web နဲ့ Mobile) အတွက် backend ကို စိတ်ကြိုက် ပြုပြင်ပေးနိုင်တဲ့ **Backends for Frontends (BFF) Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ပြောရရင်တော့ "Frontend တစ်ခုချင်းစီအတွက် သီးသန့် backend တစ်ခုစီ ထားရှိပေးတာ" ပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

ကျွန်တော်တို့ application တစ်ခု ဆောက်ပြီဆိုရင် အစပိုင်းမှာ Web UI အတွက်ပဲ စဉ်းစားပြီး backend ဆောက်ခဲ့ကြပါတယ်။ ဒါပေမဲ့ နောက်ပိုင်းမှာ Mobile app ပါ ထည့်ချင်လာတဲ့အခါ ပြဿနာ စတက်ပါပြီ။ 

Web browser နဲ့ Mobile app ရဲ့ လိုအပ်ချက်တွေက မတူကြပါဘူး:
*   **Screen Size:** Web မှာတော့ data တွေ အများကြီး ပြလို့ရပေမဲ့ Mobile မှာတော့ မျက်နှာပြင် သေးတဲ့အတွက် လိုအပ်တဲ့ data အနည်းငယ်ပဲ ပြရပါမယ်။
*   **Performance:** Mobile က network အမြဲမကောင်းနိုင်သလို၊ battery ကိစ္စတွေကြောင့် data တွေ အများကြီး ပို့တာထက် လိုအပ်တာကိုပဲ ချုံ့ပို့တာက ပိုကောင်းပါတယ်။
*   **Competing Demands:** Backend တစ်ခုတည်းကနေ Web ရော Mobile ရောကို data ပို့ပေးနေရရင် Web က တစ်ခုခု ပြင်ချင်တိုင်း Mobile ဘက်မှာပါ လိုက်ပြင်ရတာ၊ ဒါမှမဟုတ် performance ထိခိုက်တာမျိုးတွေ ဖြစ်လာနိုင်ပါတယ်။

![Architectural diagram that shows the context and problem of the Backends for Frontends pattern.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/backend-for-frontend-problem.svg)

အပေါ်က ပုံမှာ မြင်ရတဲ့အတိုင်း backend တစ်ခုတည်းကနေ platform ပေါင်းစုံကို ကိုင်တွယ်ရတာက ရှုပ်ထွေးသလို၊ အလုပ်လည်း ကြန့်ကြာစေပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် **BFF layer** တစ်ခု ထပ်ထည့်လိုက်တာပါ။ Frontend client တစ်ခုချင်းစီအတွက် သီးခြား BFF service တစ်ခုစီ ဆောက်လိုက်ပါတယ်။ ဥပမာ - Web အတွက် Web BFF၊ Mobile အတွက် Mobile BFF ဆိုပြီးတော့ပေါ့။

![Architectural diagram that shows the Backends for Frontends pattern.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/backend-for-frontend-solution.svg)

ဒီလိုလုပ်ခြင်းအားဖြင့်:
*   **Customized Experience:** Frontend client တစ်ခုချင်းစီရဲ့ လိုအပ်ချက်အတိုင်း backend ကို စိတ်ကြိုက် ပြင်လို့ရမယ်။
*   **Optimized Performance:** Mobile အတွက်ဆိုရင် data တွေကို ချုံ့ပေးတာ (Aggregation) မျိုး လုပ်ပေးနိုင်လို့ performance ပိုကောင်းလာမယ်။
*   **Independent Teams:** Web team က သူ့ရဲ့ BFF ကို သူကိုယ်တိုင် စီမံနိုင်သလို၊ Mobile team ကလည်း သူ့ရဲ့ BFF ကို သူပဲ ကိုင်တွယ်လို့ ရသွားမယ်။ တစ်ဖွဲ့နဲ့တစ်ဖွဲ့ ညှိနှိုင်းရတာ သက်သာသွားပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Operational Overhead:** Service တွေ ပိုများလာတဲ့အတွက် ထိန်းသိမ်းရတာ (Maintenance) ပိုပြီး ဝန်ပိနိုင်ပါတယ်။
*   **Code Duplication:** BFF တွေကြားမှာ တူညီတဲ့ code တွေ ထပ်နေတာမျိုး (Duplication) ဖြစ်နိုင်ပါတယ်။ ဒါကို သတိထားပြီး balance လုပ်ရပါမယ်။
*   **Latency:** Client နဲ့ အဓိက service ကြားမှာ BFF ဆိုတဲ့ layer တစ်ခု ခံလိုက်တဲ့အတွက် request တွေက အချိန်အနည်းငယ် ပိုကြာနိုင်ပါတယ်။
*   **Focus on UI Logic:** BFF ထဲမှာ UI နဲ့ ဆိုင်တဲ့ data logic တွေကိုပဲ ထားရပါမယ်။ အဓိက business logic တွေနဲ့ security ကိစ္စတွေကိုတော့ မူရင်း backend service တွေမှာပဲ ဆက်ထားသင့်ပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Shared backend တစ်ခုတည်းကို platform မျိုးစုံအတွက် သုံးရတာ အရမ်းဝန်ပိနေတဲ့အခါ။
*   Frontend တစ်ခုချင်းစီရဲ့ လိုအပ်ချက်တွေက အရမ်းကွာခြားနေတဲ့အခါ။
*   Platform တစ်ခုအတွက် သီးခြား programming language တစ်ခု သုံးချင်တဲ့အခါ။

### ဘယ်အချိန်မှာ မသုံးသင့်ဘူးလဲ?

*   Frontend တွေအားလုံးက တူညီတဲ့ data တွေကိုပဲ သုံးတာမျိုးဆိုရင်တော့ BFF ခွဲစရာ မလိုပါဘူး။
*   Frontend က တစ်ခုတည်းပဲ ရှိတာမျိုးဆိုရင်လည်း မလိုအပ်ပါဘူး။

### Workload Design

BFF pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | Frontend တစ်ခုချင်းစီအတွက် backend တွေ ခွဲထားတဲ့အတွက် တစ်ခုမှာ ပြဿနာတက်ရင် ကျန်တဲ့ platform တွေကို မထိခိုက်အောင် ကာကွယ်ပေးနိုင်ပါတယ်။ |
| [Security](https://learn.microsoft.com/en-us/azure/well-architected/security/checklist) | Platform တစ်ခုချင်းစီရဲ့ လုံခြုံရေး လိုအပ်ချက်အတိုင်း သီးခြားစီ စီမံနိုင်တဲ့အတွက် ပိုပြီး လုံခြုံစိတ်ချရပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | Mobile လိုမျိုး platform တွေအတွက် data aggregate လုပ်ပြီး ပို့ပေးနိုင်လို့ network usage သက်သာပြီး performance ပိုကောင်းစေပါတယ်။ |

### Example

အောက်က ပုံမှာဆိုရင် Mobile app နဲ့ Desktop (Web) app တို့က Azure API Management ကနေတစ်ဆင့် သူတို့ရဲ့ သီးခြား BFF (Azure Functions) တွေကို လှမ်းခေါ်နေတာကို မြင်ရမှာပါ။

![Diagram that shows the Azure BFF service architecture with API Management handling cross-cutting concerns.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/backend-for-frontend-example.svg)

*   **Mobile BFF:** ဒေတာတွေကို pagination စနစ်နဲ့ တစ်မျက်နှာချင်းစီပဲ ပို့ပေးပြီး bandwidth သက်သာအောင် လုပ်ပေးပါတယ်။
*   **Desktop BFF:** မျက်နှာပြင် ကြီးတဲ့အတွက် ဒေတာ အများကြီးကို တစ်ပြိုင်တည်း ပို့ပေးနိုင်အောင် စီစဉ်ပေးထားပါတယ်။

### Related Resources
*   [Gateway Aggregation pattern](gateway-aggregation-pattern.md)
*   [Gateway Offloading pattern](gateway-offloading-pattern.md)
*   [Gateway Routing pattern](gateway-routing-pattern.md)

အချုပ်ပြောရရင် BFF Pattern ဆိုတာ user interface တစ်ခုချင်းစီရဲ့ လိုအပ်ချက်ကို အကောင်းဆုံး ဖြည့်ဆည်းပေးနိုင်ဖို့နဲ့ development team တွေ ပိုပြီး လွတ်လပ်စွာ အလုပ်လုပ်နိုင်ဖို့ ကူညီပေးတဲ့ pattern တစ်ခု ဖြစ်ပါတယ်။
