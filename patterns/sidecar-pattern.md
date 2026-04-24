# Sidecar Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ application တစ်ခုရဲ့ ဘေးမှာ လိုအပ်တဲ့ အကူအညီပေးမယ့် function လေးတွေကို သီးခြား process တစ်ခုအနေနဲ့ တွဲဖက်ထားတဲ့ **Sidecar Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ဥပမာပေးရရင် "ဆိုင်ကယ်တစ်စီးမှာ ဘေးကနေ တွဲပါတဲ့ ဘေးတွဲ (Sidecar) လေးလိုမျိုးပါပဲ။ ဆိုင်ကယ် (Main application) က သွားချင်တဲ့နေရာကို သွားနေတုန်း၊ ဘေးတွဲ (Sidecar) က ပစ္စည်းသယ်တာ သို့မဟုတ် လူပိုတင်တာ စတဲ့ အပိုအလုပ်တွေကို ကူလုပ်ပေးသလိုမျိုး" ပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Application တွေမှာ ကိုယ့်ရဲ့ business logic အပြင် တခြား လိုအပ်တဲ့ အလုပ်တွေ (Logging, Monitoring, Security, Networking) အများကြီး ရှိပါတယ်။
*   **Tight Coupling:** ဒီအလုပ်တွေကို application ထဲမှာပဲ code တွေ ရောရေးထားရင် application က အရမ်းကြီးပြီး ရှုပ်ထွေးသွားပါတယ်။
*   **Language Dependency:** Logging library တစ်ခုကို application နဲ့ တစ်ဘာသာတည်း (ဥပမာ - C# သို့မဟုတ် Java) နဲ့ပဲ ရေးရတဲ့အတွက် နည်းပညာ ရွေးချယ်မှုမှာ ကန့်သတ်ချက် ရှိပါတယ်။
*   **Maintenance:** အဲဒီအပို feature လေးတစ်ခု ပြင်ချင်ရင်တောင် application တစ်ခုလုံးကို ပြန် deploy လုပ်နေရပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် application နဲ့ မဆိုင်တဲ့ အပိုအလုပ်တွေကို သီးခြား process သို့မဟုတ် container တစ်ခုအနေနဲ့ ခွဲထုတ်လိုက်ပြီး application နဲ့ တွဲဖက် run တာပါ။

![Diagram that shows the Sidecar pattern.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/sidecar.png)

Sidecar ရဲ့ ထူးခြားချက်တွေကတော့ -
*   **Lifecycle Sharing:** Application နဲ့ sidecar က အတူတူ ပေါ်ပေါက်လာပြီး၊ အတူတူ ပျက်စီးသွားပါတယ်။
*   **Language Independence:** Main app ကို C# နဲ့ ရေးထားပေမဲ့ sidecar ကိုတော့ Go သို့မဟုတ် Python နဲ့ ရေးလို့ ရပါတယ်။
*   **Low Latency:** Sidecar က application နဲ့ host တစ်ခုတည်းမှာပဲ ရှိနေတဲ့အတွက် အချင်းချင်း ဆက်သွယ်ရတာ အရမ်းမြန်ပါတယ်။

### Advantages (အားသာချက်များ)

*   **Isolation:** Sidecar မှာ ပြဿနာတက်ရင် application ကို တိုက်ရိုက် မထိခိုက်ပါဘူး။
*   **Extensibility:** Application ရဲ့ code ကို မပြင်ဘဲနဲ့ အပြင်ကနေ feature သစ်တွေ (ဥပမာ - SSL termination သို့မဟုတ် request routing) ထည့်နိုင်ပါတယ်။
*   **Resource Control:** Sidecar က memory သို့မဟုတ် CPU ဘယ်လောက်ပဲ သုံးရမယ်ဆိုတာကို သီးခြား ကန့်သတ်ထားနိုင်ပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Interprocess Communication:** Sidecar နဲ့ app ကြား ဘယ်လို စကားပြောမလဲ (ဥပမာ - HTTP သို့မဟုတ် gRPC) ဆိုတာကို စနစ်တကျ ရွေးချယ်ရပါမယ်။
*   **Overhead:** Application အသေးလေးတွေအတွက် sidecar တစ်ခုစီ လိုက်ထည့်ပေးနေရင် resource တွေ အလဟဿ ဖြစ်နိုင်ပါတယ်။
*   **Deployment Complexity:** Container တွေ အများကြီးကို စီမံခန့်ခွဲရတဲ့အတွက် deployment ပိုင်းမှာ ပိုရှုပ်ထွေးနိုင်ပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   ဘာသာစကားမျိုးစုံ (Polyglot) နဲ့ ရေးထားတဲ့ microservices တွေမှာ common features တွေ ပေးချင်တဲ့အခါ။
*   Application code ကို မပြင်ချင်ဘဲ အပြင်ကနေ monitoring သို့မဟုတ် security features တွေ ဖြည့်စွက်ချင်တဲ့အခါ။
*   External components တွေကို ကိုယ့် app ရဲ့ lifecycle နဲ့ တွဲထားချင်တဲ့အခါ။

### Workload Design

Sidecar pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Security](https://learn.microsoft.com/en-us/azure/well-architected/security/checklist) | Encryption သို့မဟုတ် identity controls တွေကို sidecar ထဲမှာ ထည့်ထားခြင်းအားဖြင့် app components တွေကို ပိုမို လုံခြုံစေပါတယ်။ |
| [Operational Excellence](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/checklist) | Observability tools တွေကို app code နဲ့ မရောဘဲ လွတ်လပ်စွာ update လုပ်နိုင်ပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | Common tasks တွေကို ဗဟိုပြု ထားရှိနိုင်တဲ့အတွက် application instance တိုင်းမှာ logic တွေ ထပ်နေတာကို လျှော့ချပေးပါတယ်။ |

### Real-world Examples

*   **Dapr (Distributed Application Runtime):** Sidecar ကို သုံးပြီး state management, service discovery စတဲ့ အလုပ်တွေကို ကူလုပ်ပေးပါတယ်။
*   **Service Mesh (Istio/Linkerd):** Proxy sidecar ကို သုံးပြီး traffic routing နဲ့ mTLS တို့ကို app code မလိုဘဲ လုပ်ဆောင်ပေးပါတယ်။
*   **OpenTelemetry Collector:** Logs နဲ့ metrics တွေကို app ဆီကနေ ယူပြီး external system တွေဆီ ပို့ပေးပါတယ်။

### Related Resources
*   [Ambassador pattern](ambassador-pattern.md)
*   [Gateway Offloading pattern](gateway-offloading-pattern.md)

အချုပ်ပြောရရင် Sidecar Pattern ဆိုတာ application ရဲ့ core business logic ကို သန့်ရှင်းနေစေပြီး၊ လိုအပ်တဲ့ အပို features တွေကို လိုက်လျောညီထွေရှိရှိနဲ့ စနစ်တကျ ဖြည့်ဆည်းပေးနိုင်တဲ့ ခေတ်မီ architecture တစ်ခု ဖြစ်ပါတယ်။
