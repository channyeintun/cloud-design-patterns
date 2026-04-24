# Gateway Aggregation Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ client ဘက်ကနေ backend service တွေဆီကို request တွေအများကြီး ခဏခဏ ပို့နေမယ့်အစား၊ gateway တစ်ခုကနေ စုစည်းပြီး တစ်ချက်တည်းနဲ့ အကုန်လုပ်ပေးတဲ့ **Gateway Aggregation Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ပြောရရင်တော့ "ဈေးဝယ်ထွက်တဲ့အခါ ဆိုင်တိုင်းကို တစ်ခေါက်ချင်းစီ သွားဝယ်မနေဘဲ၊ ကိုယ်စားလှယ် (Gateway) တစ်ယောက်ကို စာရင်းပေးလိုက်ပြီး သူက အကုန်ဝယ်ပေးလိုက်တာ" မျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Microservices architecture မှာ အလုပ်တစ်ခုပြီးဖို့အတွက် service တွေအများကြီးဆီကို လှမ်းခေါ်ရလေ့ရှိပါတယ်။ ဥပမာ - Order တစ်ခုအကြောင်း သိချင်ရင် Order Service, Product Service နဲ့ User Service ၃ ခုလုံးကို လှမ်းမေးရတာမျိုးပေါ့။ ဒါက client ဘက်မှာ အောက်ပါပြဿနာတွေ ဖြစ်စေပါတယ် -

*   **Chattiness:** Request တွေအများကြီး ပို့နေရတဲ့အတွက် network ဝန်ပိပါတယ်။ အထူးသဖြင့် internet နှေးတဲ့ mobile network တွေမှာဆိုရင် ပိုသိသာပါတယ်။
*   **Performance:** Request တစ်ခုချင်းစီအတွက် connection အသစ်တွေ ဆောက်ရတာ၊ စောင့်ရတာတွေက application ကို နှေးကွေးစေပါတယ်။
*   **Complexity:** Client ဘက်မှာ service တွေအားလုံးရဲ့ address တွေကို သိနေရပြီး၊ ပြန်လာတဲ့ data တွေကိုလည်း ကိုယ်တိုင် ပြန်ပေါင်းနေရပါတယ်။

![Problem diagram for the Gateway Aggregation pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/gateway-aggregation-problem.png)

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် client နဲ့ backend service တွေကြားမှာ **Gateway** တစ်ခု ခံလိုက်တာပါ။ Client က gateway ဆီကို request တစ်ခုပဲ ပို့လိုက်ရုံပါပဲ။

![Solution diagram for the Gateway Aggregation pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/gateway-aggregation.png)

အလုပ်လုပ်ပုံ အဆင့်ဆင့် -
1.  **Single Request:** Client က gateway ဆီကို request တစ်ခု ပို့ပါတယ်။
2.  **Dispatch:** Gateway က အဲဒီ request ကို ခွဲခြမ်းပြီး သက်ဆိုင်ရာ backend service တွေဆီကို ပြိုင်တူ (Parallel) လှမ်းပို့ပေးပါတယ်။
3.  **Aggregate:** Service တွေဆီက ပြန်လာတဲ့ data တွေကို gateway က စုစည်း (Aggregate) လိုက်ပါတယ်။
4.  **Single Response:** စုစည်းထားတဲ့ data အားလုံးကို client ဆီကို response တစ်ခုတည်းအနေနဲ့ ပြန်ပို့ပေးပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Single Point of Failure:** Gateway သာ ဒေါင်းသွားရင် backend service တွေ အကောင်းအတိုင်းရှိနေပေမဲ့ client က သုံးလို့ရမှာ မဟုတ်ပါဘူး။ ဒါကြောင့် gateway ကို high availability ဖြစ်အောင် လုပ်ထားရပါမယ်။
*   **Bottleneck:** Gateway က request တွေအများကြီးကို စုပြီး လုပ်ပေးရတဲ့အတွက် ဝန်ပိပြီး နှေးသွားနိုင်ပါတယ်။ Scale ကောင်းကောင်း လုပ်နိုင်ဖို့ လိုအပ်ပါတယ်။
*   **Latency:** Gateway က backend service တွေနဲ့ နီးတဲ့နေရာမှာ ရှိနေသင့်ပါတယ်။
*   **Resiliency:** Backend service တစ်ခုက နှေးနေရင် သို့မဟုတ် ပျက်နေရင် gateway က ဘယ်လို တုံ့ပြန်မလဲဆိုတာ စဉ်းစားထားရပါမယ် (ဥပမာ - [Circuit Breaker](circuit-breaker-pattern.md) သုံးတာမျိုး)။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Client တစ်ခုက အလုပ်တစ်ခုလုပ်ဖို့ backend service တွေအများကြီးနဲ့ စကားပြောရတဲ့အခါ။
*   Client က internet latency များတဲ့ (ဥပမာ - Cellular network) နေရာတွေမှာ ရှိနေတဲ့အခါ။
*   Backend service တွေရဲ့ address တွေကို client ဘက်မှာ လိုက်မမှတ်ချင်တဲ့အခါ။

### Workload Design

Gateway Aggregation pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | Transient fault handling တွေကို တစ်နေရာတည်း (Gateway) မှာပဲ စုပြီး လုပ်ဆောင်နိုင်ပါတယ်။ |
| [Security](https://learn.microsoft.com/en-us/azure/well-architected/security/checklist) | Backend service တွေကို အပြင်ကို တိုက်ရိုက် မပြတော့ဘဲ gateway အနောက်မှာ ဝှက်ထားနိုင်တဲ့အတွက် security ပိုကောင်းစေပါတယ်။ |
| [Operational Excellence](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/checklist) | Client ဘက်က code တွေကို ပြောင်းစရာမလိုဘဲ backend service Implementation တွေကို လွတ်လပ်စွာ ပြောင်းလဲနိုင်ပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | Connection အများကြီး ဆောက်ရတာကို လျှော့ချပေးပြီး caching စနစ်တွေပါ ထည့်ထားနိုင်တဲ့အတွက် ပိုမိုမြန်ဆန်စေပါတယ်။ |

### Example (NGINX with Lua)

အောက်က example ကတော့ NGINX မှာ Lua script သုံးပြီး request တွေကို စုစည်းပေးတဲ့ ပုံစံလေးပါ။

```lua
location = /batch {
  content_by_lua '
    ngx.req.read_body()
    local cjson = require "cjson"
    local batch = cjson.decode(ngx.req.get_body_data())["batch"]

    local requests = {}
    for i, item in ipairs(batch) do
      table.insert(requests, {item.relative_url, { method = ngx.HTTP_GET}})
    end

    local resps = { ngx.location.capture_multi(requests) }
    -- Responses တွေကို စုစည်းပြီး ပြန်ပို့ပေးတဲ့ အပိုင်း
    ...
  ';
}
```

### Related Resources
*   [Backends for Frontends pattern](backends-for-frontends-pattern.md)
*   [Gateway Offloading pattern](gateway-offloading-pattern.md)
*   [Gateway Routing pattern](gateway-routing-pattern.md)

အချုပ်ပြောရရင် Gateway Aggregation Pattern ဆိုတာ ရှုပ်ထွေးတဲ့ backend ခေါ်ဆိုမှုတွေကို gateway တစ်ခုထဲမှာ စုစည်းပေးခြင်းအားဖြင့် client ဘက်မှာ ပိုမိုမြန်ဆန်ပြီး ရိုးရှင်းတဲ့ application တွေကို တည်ဆောက်နိုင်စေတဲ့ နည်းလမ်းကောင်းတစ်ခု ဖြစ်ပါတယ်။
