# Gateway Routing Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ client ဘက်ကနေ endpoint တစ်ခုတည်းကိုပဲ လှမ်းခေါ်လိုက်ရုံနဲ့ အနောက်က သက်ဆိုင်ရာ service ပေါင်းစုံဆီကို လမ်းကြောင်းခွဲပေးတဲ့ **Gateway Routing Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ပြောရရင်တော့ "ဟိုတယ်တစ်ခုကို ရောက်တဲ့အခါ အခန်းနံပါတ်တွေ လိုက်မှတ်နေစရာမလိုဘဲ၊ ဧည့်ကြို (Gateway) ကိုပဲ ပြောလိုက်ရင် သူက သက်ဆိုင်ရာ အခန်းဆီကို လိုက်ပို့ပေးလိုက်တာ" မျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Application တစ်ခုမှာ service တွေအများကြီး (ဥပမာ - Search, Cart, Checkout) ရှိလာတဲ့အခါ client ဘက်မှာ အောက်ပါ အခက်အခဲတွေ ရှိနိုင်ပါတယ် -
*   **Multiple Endpoints:** Client က service တစ်ခုချင်းစီရဲ့ address တွေကို လိုက်မှတ်နေရပါတယ်။ တစ်ခုခု ပြောင်းသွားရင် client code မှာ လိုက်ပြင်ရပါတယ်။
*   **Load Balancing:** Service တစ်ခုတည်းကို instances အများကြီး run ထားရင် ဘယ် instance ဆီ သွားရမလဲဆိုတာ client က မသိနိုင်ပါဘူး။
*   **Version Management:** Service ရဲ့ version အသစ် (ဥပမာ - v1.1) ထွက်လာရင် user အချို့ကို အသစ်ဆီ ပို့ချင်တာမျိုး (Blue-green deployment) လုပ်ဖို့ ခက်ခဲပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် service တွေရဲ့ အရှေ့မှာ **Gateway** တစ်ခု ခံလိုက်တာပါ။ Client က gateway ရဲ့ address တစ်ခုတည်းကိုပဲ သိဖို့ လိုပါတယ်။ Gateway ကနေမှ request ရဲ့ URL သို့မဟုတ် header အပေါ် မူတည်ပြီး သက်ဆိုင်ရာ service ဆီကို လမ်းကြောင်းလွှဲ (Route) ပေးလိုက်တာပါ။

#### ၁။ Multiple Disparate Services (မတူညီတဲ့ service များဆီ လမ်းကြောင်းပြခြင်း)
Client က `/search` လို့ ခေါ်ရင် Search Service ဆီပို့မယ်၊ `/cart` လို့ ခေါ်ရင် Cart Service ဆီ ပို့မယ်။

![Diagram of the gateway sitting in front of a search service, a checkout service, an order history service, a cart service and a reviews service.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/gateway-multiple-services.png)

#### ၂။ Multiple Instances (Service တစ်ခုတည်းကို နေရာအနှံ့ ခွဲထားခြင်း)
User နဲ့ နီးစပ်ရာ region မှာရှိတဲ့ service instance ဆီကို လမ်းကြောင်းလွှဲပေးနိုင်ပါတယ်။

![Diagram of the gateway sitting in front of a search service in region 1 and a search service in region 2.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/gateway-multiple-regions.png)

#### ၃။ Multiple Versions (Version အသစ်များကို စမ်းသပ်ခြင်း)
User အချို့ကို version အဟောင်းဆီ ပို့ထားပြီး၊ တချို့ကိုတော့ version အသစ်ဆီ လွှဲပေးတာမျိုးကို gateway မှာတင် config ပြောင်းပြီး လုပ်နိုင်ပါတယ်။

![Diagram of the gateway sitting in front of a search service version 1 and a search service version 1.1.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/gateway-multiple-versions.png)

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Single Point of Failure:** Gateway သာ ပျက်သွားရင် ဘယ် service ဆီမှ သွားလို့ရမှာ မဟုတ်တော့ပါဘူး။ ဒါကြောင့် gateway ကို redundancy ထားရှိဖို့ လိုပါတယ်။
*   **Bottleneck:** Gateway က request တွေအများကြီးကို ကိုင်တွယ်ရတဲ့အတွက် scale လုပ်နိုင်ဖို့ အရမ်းအရေးကြီးပါတယ်။
*   **Layer 7 Routing:** ဒီ pattern က request ရဲ့ path (URL) သို့မဟုတ် headers တွေအပေါ် မူတည်ပြီး ခွဲခြားတာ ဖြစ်တဲ့အတွက် Layer 7 routing လို့ ခေါ်ပါတယ်။
*   **Public vs Internal:** Gateway ကိုပဲ အပြင်ကို ဖွင့်ပေးထားပြီး၊ backend service တွေကိုတော့ gateway ကပဲ သွားလို့ရတဲ့ internal network ထဲမှာ ဝှက်ထားသင့်ပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Service တွေအများကြီးကို endpoint တစ်ခုတည်းကနေပဲ အလွယ်တကူ သုံးစေချင်တဲ့အခါ။
*   Client နဲ့ backend ကြားမှာ layer တစ်ခု ခံပြီး abstraction လုပ်ချင်တဲ့အခါ (Backend ပြောင်းလဲမှုတွေက client ကို မထိခိုက်စေချင်တဲ့အခါ)။
*   Deployment strategies (ဥပမာ - Canary release, Blue-green deployment) တွေကို သုံးချင်တဲ့အခါ။

### Workload Design

Gateway Routing pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | ကျန်းမာသန်စွမ်းတဲ့ (Healthy) nodes တွေဆီကိုပဲ request တွေ ပို့ပေးနိုင်အောင် လုပ်ဆောင်နိုင်ပါတယ်။ |
| [Operational Excellence](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/checklist) | Safe deployment တွေနဲ့ platform transitions တွေကို client ဘက်က code ပြောင်းစရာမလိုဘဲ လုပ်ဆောင်နိုင်စေပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | Request တွေကို backend nodes တွေဆီမှာ ဝေမျှပေးခြင်း (Load balancing) အားဖြင့် performance ပိုကောင်းစေပါတယ်။ |

### Example

Azure မှာဆိုရင် [Azure Application Gateway](https://learn.microsoft.com/en-us/azure/application-gateway/tutorial-multiple-sites-cli) (Regional) သို့မဟုတ် [Azure Front Door](https://learn.microsoft.com/en-us/azure/frontdoor) (Global) တို့ကို သုံးပြီး ဒီ pattern ကို implement လုပ်နိုင်ပါတယ်။

**NGINX Example (Router):**
```console
server {
    listen 80;
    server_name domain.com;

    location /app1 {
        proxy_pass http://10.0.3.10:80;
    }
    location /app2 {
        proxy_pass http://10.0.3.20:80;
    }
}
```

### Related Resources
*   [Backends for Frontends pattern](backends-for-frontends-pattern.md)
*   [Gateway Aggregation pattern](gateway-aggregation-pattern.md)
*   [Gateway Offloading pattern](gateway-offloading-pattern.md)

အချုပ်ပြောရရင် Gateway Routing Pattern ဆိုတာ backend က service တွေ ဘယ်လောက်ပဲ များများ၊ client ဘက်မှာတော့ endpoint တစ်ခုတည်းနဲ့တင် အကုန်လုံးကို စနစ်တကျနဲ့ စိတ်ချလက်ချ အသုံးပြုနိုင်အောင် ဖန်တီးပေးတဲ့ နည်းလမ်းကောင်းတစ်ခု ဖြစ်ပါတယ်။
