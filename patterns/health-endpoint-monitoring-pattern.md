# Health Endpoint Monitoring Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ application ကောင်းကောင်း အလုပ်လုပ်နေလားဆိုတာကို အပြင်ကနေ အမြဲတမ်း စောင့်ကြည့် စစ်ဆေးနိုင်ဖို့အတွက် အထူးပြုလုပ်ထားတဲ့ endpoint လေးတွေ ထားရှိတဲ့ **Health Endpoint Monitoring Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ပြောရရင်တော့ "ကျန်းမာရေး စစ်ဆေးဖို့အတွက် အမြဲတမ်း အချက်ပြနေတဲ့ စက်လေးတစ်လုံး တပ်ထားသလိုမျိုး၊ ကိုယ့် application က 'ငါ အဆင်ပြေတယ်' လို့ ပြောနိုင်အောင် လုပ်ထားတာ" မျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Cloud ပေါ်မှာ run နေတဲ့ application တစ်ခုက အကြောင်းအမျိုးမျိုးကြောင့် ပျက်သွားနိုင်ပါတယ်။ Network နှေးတာ၊ database ချိတ်မရတာ၊ server ဝန်ပိတာ စတာတွေ ဖြစ်နိုင်ပါတယ်။

ပုံမှန်အားဖြင့် server က run နေရုံနဲ့ application က အဆင်ပြေနေပြီလို့ ပြောလို့မရပါဘူး။ ဥပမာ - Server ကတော့ တက်နေတယ်၊ ဒါပေမဲ့ backend database နဲ့ ချိတ်မရလို့ user က login ဝင်မရတော့ဘူးဆိုရင် အဲဒီ application က ကျန်းမာရေး မကောင်းတော့ပါဘူး။ ဒါကြောင့် application ရဲ့ အတွင်းပိုင်း အခြေအနေကိုပါ သိနိုင်ဖို့ လိုအပ်လာပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့ application ထဲမှာ ကျန်းမာရေးစစ်ဆေးတဲ့ endpoint တစ်ခု (ဥပမာ - `/health`) ကို သီးသန့် ဖွင့်ပေးထားရပါမယ်။ အပြင်ကနေ monitoring tool တစ်ခုခုက အဲဒီ endpoint ကို အမြဲတမ်း လှမ်းခေါ်ပြီး စစ်ဆေးနေမှာ ဖြစ်ပါတယ်။

![Architecture diagram that shows components that health monitoring checks. Examples include an app, its storage and database, and a content delivery network.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/health-endpoint-monitoring-pattern.png)

အလုပ်လုပ်ပုံမှာ အဓိက အချက် ၂ ချက် ရှိပါတယ် -
1.  **Checks:** Endpoint ကို လှမ်းခေါ်လိုက်တဲ့အခါ application က database ချိတ်ရလား၊ storage တွေ အဆင်ပြေလား၊ တခြား လိုအပ်တဲ့ service တွေ အလုပ်လုပ်လားဆိုတာကို အတွင်းပိုင်းမှာ စစ်ဆေးလိုက်ပါတယ်။
2.  **Analysis:** စစ်ဆေးပြီးလို့ အားလုံး အဆင်ပြေရင် HTTP 200 (OK) ပြန်ပေးမယ်၊ တစ်ခုခု မှားနေရင်တော့ error code (ဥပမာ - 500 သို့မဟုတ် 503) ပြန်ပေးမှာ ဖြစ်ပါတယ်။ Monitoring tool က အဲဒီ code ကို ကြည့်ပြီး system အခြေအနေကို ဆုံးဖြတ်ပါတယ်။

### Typical Checks (ဘာတွေကို စစ်ဆေးသင့်သလဲ?)

*   **Status Code:** အနည်းဆုံးတော့ HTTP 200 ပြန်လာလားဆိုတာ စစ်ရပါမယ်။
*   **Content Validation:** Response ထဲမှာပါတဲ့ စာသားတွေက မှန်ကန်ရဲ့လားဆိုတာ စစ်တာမျိုးပါ။ (ဥပမာ - "Database: Online" လို့ ပါရဲ့လား)။
*   **Response Time:** အဖြေပြန်လာဖို့ ဘယ်လောက်ကြာလဲဆိုတာ စစ်တာပါ။ နှေးလာရင် တစ်ခုခု ပြဿနာရှိနေပြီလို့ ယူဆနိုင်ပါတယ်။
*   **External Resources:** Application က သုံးနေတဲ့ တခြား ပြင်ပ services တွေ (ဥပမာ - CDN, API) အလုပ်လုပ်လားဆိုတာ စစ်တာပါ။
*   **TLS Certificates:** SSL/TLS လက်မှတ်တွေ သက်တမ်းကုန်ခါနီးပြီလားဆိုတာပါ စစ်နိုင်ပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Granularity:** Endpoint တစ်ခုတည်းမှာ အကုန်စစ်မလား၊ ဒါမှမဟုတ် အရေးကြီးတဲ့ service တွေအတွက် endpoint တစ်ခုစီ ခွဲထားမလားဆိုတာ စဉ်းစားရပါမယ်။
*   **Security:** ဒီ endpoint ကို လူတိုင်း လှမ်းခေါ်ပြီး system အကြောင်းတွေ လိုက်မေးနေလို့ မရအောင် security (ဥပမာ - API key သို့မဟုတ် IP restriction) ထည့်ထားဖို့ လိုအပ်ပါတယ်။
*   **Impact on Performance:** ကျန်းမာရေး ခဏခဏ စစ်နေရင် application မှာ ဝန်ပိနိုင်ပါတယ်။ ဒါကြောင့် စစ်ဆေးမှုတွေကို အရမ်းမများစေဘဲ ပေါ့ပေါ့ပါးပါး ဖြစ်အောင် လုပ်ရပါမယ်။
*   **Caching:** ခဏခဏ စစ်မယ့်အစား စစ်ထားတဲ့ အဖြေကို ခဏသိမ်း (Cache) ထားပြီး အဲဒီ cached value ကိုပဲ ပြန်ပေးတာမျိုးလည်း လုပ်နိုင်ပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Application က အမြဲတမ်း အလုပ်လုပ်နေလားဆိုတာကို သိချင်တဲ့အခါ။
*   Load Balancer က ကျန်းမာတဲ့ server ဆီကိုပဲ requests တွေ ပို့ပေးနိုင်အောင် လုပ်ချင်တဲ့အခါ (Liveness/Readiness probes)။
*   SLA (Service Level Agreement) ပြည့်မီအောင် စောင့်ကြည့်ချင်တဲ့အခါ။

### Workload Design

Health Endpoint Monitoring pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | Alerting နဲ့ dashboarding အတွက် အချက်အလက်တွေ ပေးနိုင်သလို၊ system ကိုယ်တိုင်က ပျက်နေတဲ့ node ကို သိပြီး ပြန်ပြင်နိုင်အောင် (Self-healing) ကူညီပေးပါတယ်။ |
| [Operational Excellence](https://learn.microsoft.com/en-us/operational-excellence/checklist) | ပြဿနာတွေကို စောစောစီးစီး သိရှိပြီး triage လုပ်ရလွယ်ကူစေပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | ကျန်းမာတဲ့ node တွေဆီကိုပဲ traffic လွှဲပေးတဲ့အတွက် load balancing ပိုမို ထိရောက်စေပါတယ်။ |

### Example (ASP.NET Health Checks)

ASP.NET မှာဆိုရင် built-in ပါဝင်တဲ့ health check libraries တွေကို သုံးပြီး database connectivity, memory usage စတာတွေကို လွယ်လွယ်ကူကူ စစ်ဆေးနိုင်ပါတယ်။

**Azure Tools:**
*   **Azure Monitor:** တစ်ကမ္ဘာလုံးကနေ ကိုယ့် application ကို လှမ်းစစ်ပေးနိုင်ပါတယ်။
*   **Traffic Manager / Front Door:** Health probe တွေကို သုံးပြီး ဒေါင်းနေတဲ့ region ကို traffic မပို့ဘဲ ကျန်းမာတဲ့ region ဆီကို အလိုအလျောက် လမ်းကြောင်းလွှဲပေးပါတယ်။

### Related Resources
*   [External Configuration Store pattern](external-configuration-store-pattern.md)
*   [Circuit Breaker pattern](circuit-breaker-pattern.md)
*   [Gateway Routing pattern](gateway-routing-pattern.md)

အချုပ်ပြောရရင် Health Endpoint Monitoring Pattern ဆိုတာ ကိုယ့် application ရဲ့ အတွင်းရေးကို အမြဲတမ်း စောင့်ကြည့်နေခြင်းအားဖြင့် ပြဿနာတွေကြီးမလာခင် ကြိုတင်သိရှိပြီး အမြန်ဆုံး ပြုပြင်နိုင်အောင် ကူညီပေးတဲ့ မရှိမဖြစ် pattern တစ်ခု ဖြစ်ပါတယ်။
