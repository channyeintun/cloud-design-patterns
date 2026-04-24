# Gateway Offloading Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ service တိုင်းမှာ တူညီတဲ့ အလုပ်တွေ (ဥပမာ - လုံခြုံရေး၊ SSL) ကို ထပ်ခါထပ်ခါ လုပ်နေမယ့်အစား၊ အရှေ့က gateway တစ်ခုမှာတင် အပြီးသတ် လုပ်ဆောင်ပေးလိုက်တဲ့ **Gateway Offloading Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ပြောရရင်တော့ "ရုံးခန်းထဲကို လူတိုင်း အဝင်အထွက်လုပ်တဲ့အခါ အခန်းတိုင်းမှာ မှတ်ပုံတင် စစ်မနေတော့ဘဲ၊ အရှေ့က ဧည့်ကြိုကောင်တာ (Gateway) မှာတင် စစ်ဆေးမှုအားလုံးကို အပြီးလုပ်လိုက်တာ" မျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Application တစ်ခုမှာ service ပေါင်းစုံ ရှိနေတဲ့အခါ service တိုင်းမှာ အောက်ပါ အလုပ်တွေကို လိုက်လုပ်နေရရင် ပြဿနာရှိနိုင်ပါတယ် -

*   **Administrative Overhead:** SSL certificates စီမံတာ၊ authentication လုပ်တာတွေကို service တိုင်းမှာ လိုက်လုပ်နေရရင် update တစ်ခုလုပ်တိုင်း အကုန်လိုက်ပြင်ရလို့ လက်ဝင်ပါတယ်။
*   **Specialized Skills:** လုံခြုံရေးဆိုင်ရာ ကိစ္စတွေ (ဥပမာ - Certificate management, Token validation) က ကျွမ်းကျင်ပညာရှင်တွေ လိုအပ်ပါတယ်။ Service team တိုင်းက ဒါတွေကို ကျွမ်းကျင်ဖို့ မလွယ်ပါဘူး။
*   **Redundancy:** တူညီတဲ့ code တွေ၊ configuration တွေကို နေရာတိုင်းမှာ ထပ်ခါထပ်ခါ ရေးနေရတဲ့အတွက် အမှားပါနိုင်ခြေ ပိုများပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် service တွေအားလုံးမှာ ဘုံသုံးနေတဲ့ (Cross-cutting concerns) အလုပ်တွေကို Gateway ဆီကို လွှဲပေးလိုက်တာ (Offload လုပ်လိုက်တာ) ပါ။

![Diagram of the Gateway Offloading pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/gateway-offload.png)

Gateway မှာ offload လုပ်လေ့ရှိတဲ့ အလုပ်တွေကတော့ -
*   **SSL Termination:** Client ဆီကလာတဲ့ encrypted (HTTPS) connection ကို gateway မှာပဲ ဖြည်ချလိုက်ပြီး backend service တွေဆီကိုတော့ ရိုးရိုး HTTP နဲ့ပဲ ပို့တာမျိုးပါ။
*   **Authentication & Authorization:** User က ဘယ်သူလဲ၊ ဘာတွေလုပ်ခွင့်ရှိလဲဆိုတာကို gateway မှာတင် စစ်ဆေးလိုက်တာပါ။
*   **Throttling:** User တစ်ယောက်က request တွေ အရမ်းများများ ပို့နေရင် gateway မှာတင် တားဆီးလိုက်တာပါ။
*   **Logging & Monitoring:** Requests တွေအားလုံးရဲ့ မှတ်တမ်းကို တစ်နေရာတည်းမှာ စုစည်းပြီး သိမ်းဆည်းတာပါ။

### Advantages (အားသာချက်များ)

*   **Simplified Services:** Backend service တွေက သူတို့လုပ်ရမယ့် အဓိက အလုပ် (Business logic) ကိုပဲ အာရုံစိုက်နိုင်သွားပါတယ်။ SSL configuration တွေ၊ auth logic တွေ ရေးစရာ မလိုတော့ပါဘူး။
*   **Specialized Teams:** လုံခြုံရေးပိုင်းကို ကျွမ်းကျင်တဲ့ team က gateway ကိုပဲ စီမံလိုက်ရုံနဲ့ service အားလုံး လုံခြုံသွားမှာ ဖြစ်ပါတယ်။
*   **Consistency:** Logging နဲ့ monitoring တွေကို တစ်နေရာတည်းမှာ စံသတ်မှတ်ချက်တစ်ခုတည်းနဲ့ လုပ်ဆောင်နိုင်ပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **High Availability:** Gateway က အလုပ်တွေအများကြီး လုပ်ပေးရတဲ့အတွက် သူသာ ပျက်သွားရင် system တစ်ခုလုံး ရပ်သွားနိုင်ပါတယ်။ ဒါကြောင့် Redundant instances တွေ ထားရှိရပါမယ်။
*   **Bottleneck:** Gateway က backend service တွေထက် အရင် ဝန်ပိသွားနိုင်ပါတယ်။ Scale ကောင်းကောင်း လုပ်နိုင်ဖို့ လိုပါတယ်။
*   **No Business Logic:** Gateway ထဲမှာ application ရဲ့ business logic တွေကို သွားမရေးမိဖို့ သတိထားရပါမယ်။ Gateway ရဲ့ တာဝန်က ကူညီပေးဖို့ (Proxy/Broker) သက်သက်ပဲ ဖြစ်ရပါမယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Service အားလုံးမှာ SSL certificates သို့မဟုတ် authentication တွေ တူညီနေတဲ့အခါ။
*   Network လုံခြုံရေး၊ throttling စတဲ့ အလုပ်တွေကို သီးခြား team တစ်ခုကပဲ စီမံစေချင်တဲ့အခါ။
*   Backend service တွေရဲ့ ဝန်ထုတ်ဝန်ပိုးကို လျှော့ချချင်တဲ့အခါ။

### Workload Design

Gateway Offloading pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | Backend service တွေရဲ့ code ကို ရိုးရှင်းစေပြီး platform ကပေးတဲ့ စိတ်ချရတဲ့ feature တွေကို သုံးနိုင်စေပါတယ်။ |
| [Security](https://learn.microsoft.com/en-us/azure/well-architected/security/checklist) | Web application firewalls (WAF) နဲ့ TLS connections တွေကို တစ်နေရာတည်းမှာ စုစည်းပြီး ထိန်းချုပ်နိုင်ပါတယ်။ |
| [Cost Optimization](https://learn.microsoft.com/en-us/azure/well-architected/cost-optimization/checklist) | Node တိုင်းမှာ resource တွေ လိုက်သုံးမယ့်အစား gateway မှာ စုပြီး လုပ်ဆောင်တဲ့အတွက် ကုန်ကျစရိတ် ပိုသက်သာနိုင်ပါတယ်။ |
| [Operational Excellence](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/checklist) | Configuration တွေနဲ့ upkeep အလုပ်တွေကို တစ်နေရာတည်းကနေပဲ စနစ်တကျ လုပ်ဆောင်နိုင်ပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | Backend node တွေရဲ့ resources ကို သက်သာစေပြီး gateway အပိုင်းကို သီးခြား optimized လုပ်နိုင်ပါတယ်။ |

### Example

Azure မှာဆိုရင် [Azure Application Gateway](https://learn.microsoft.com/en-us/azure/application-gateway/tutorial-ssl-cli) ကို သုံးပြီး SSL termination ကို အလွယ်တကူ လုပ်ဆောင်နိုင်ပါတယ်။

**NGINX Example (SSL Termination):**
```console
server {
    listen 443;
    ssl on;
    ssl_certificate /etc/nginx/ssl/domain.cer;
    ssl_certificate_key /etc/nginx/ssl/domain.key;

    location / {
        proxy_pass http://backend_server; -- Backend ဆီကို HTTP နဲ့ပဲ ပို့မယ်
    }
}
```

### Related Resources
*   [Backends for Frontends pattern](backends-for-frontends-pattern.md)
*   [Gateway Aggregation pattern](gateway-aggregation-pattern.md)
*   [Gateway Routing pattern](gateway-routing-pattern.md)

အချုပ်ပြောရရင် Gateway Offloading Pattern ဆိုတာ ဘုံသုံးအလုပ်တွေကို gateway တစ်ခုဆီ လွှဲပြောင်းပေးလိုက်ခြင်းအားဖြင့် backend service တွေကို ပိုမိုရိုးရှင်း၊ မြန်ဆန်ပြီး စီမံရလွယ်ကူအောင် လုပ်ဆောင်ပေးတဲ့ နည်းလမ်းကောင်းတစ်ခု ဖြစ်ပါတယ်။
