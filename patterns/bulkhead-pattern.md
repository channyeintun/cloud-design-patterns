# Bulkhead Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ system တစ်ခုလုံး ပျက်မသွားအောင် အခန်းကဏ္ဍလိုက် သီးခြားစီ ခွဲထုတ်ထားတဲ့ **Bulkhead Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို "Cell-based architecture" လို့လည်း ခေါ်ကြပါတယ်။ 

ဒီ pattern ရဲ့ နာမည်က သင်္ဘောတွေရဲ့ ဝမ်းဗိုက်ထဲမှာ ရေလုံအောင် ကာရံထားတဲ့ အခန်းတွေ (Bulkheads) ကနေ ဆင်းသက်လာတာပါ။ အကယ်၍ သင်္ဘောရဲ့ တစ်နေရာက ပေါက်သွားရင်တောင် အဲဒီအခန်းထဲမှာပဲ ရေဝင်ပြီး ကျန်တဲ့အခန်းတွေက လုံနေတဲ့အတွက် သင်္ဘောတစ်စီးလုံး မြုပ်မသွားအောင် ကာကွယ်ပေးနိုင်ပါတယ်။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Cloud-based application တစ်ခုမှာ service ပေါင်းစုံ ရှိနိုင်ပါတယ်။ အဲဒီ service တစ်ခုခုက ဝန်ပိသွားတာမျိုး ဒါမှမဟုတ် error တက်သွားတာမျိုး ဖြစ်ရင် အဲဒီ service ကို သုံးနေတဲ့ user အားလုံးကို ထိခိုက်စေပါတယ်။

ပိုဆိုးတာက client တစ်ခုက service ပေါင်းစုံကို တစ်ပြိုင်တည်း လှမ်းခေါ်နေတဲ့အခါမှာ ဖြစ်ပါတယ်။ အကယ်၍ service တစ်ခုက နှေးနေရင် client ရဲ့ connection pool သို့မဟုတ် resource တွေက အဲဒီနှေးနေတဲ့ service မှာပဲ သွားပိတ်မိနေတတ်ပါတယ်။ ကြာလာရင် client မှာ တခြား service တွေကို လှမ်းခေါ်ဖို့ resource မကျန်တော့ဘဲ system တစ်ခုလုံး ရပ်တန့်သွားတဲ့ (Cascading failure) ပြဿနာ ကြုံရနိုင်ပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် service instances တွေကို အစုအဖွဲ့လိုက် (Pools) ခွဲထုတ်လိုက်တာပါ။ ဥပမာ - အရေးကြီးတဲ့ user တွေအတွက် သီးခြား pool တစ်ခု၊ သာမန် user တွေအတွက် သီးခြား pool တစ်ခု ခွဲထားတာမျိုးပေါ့။ ဒါဆိုရင် သာမန် user တွေဘက်မှာ ဝန်ပိသွားရင်တောင် အရေးကြီးတဲ့ user တွေရဲ့ service က ဆက်ပြီး အလုပ်လုပ်နေမှာ ဖြစ်ပါတယ်။

![Diagram that shows bulkheads structured around connection pools that call individual services.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/bulkhead-connection-pool.png)

အပေါ်က ပုံမှာ မြင်ရတဲ့အတိုင်း connection pool တွေကို service တစ်ခုချင်းစီအတွက် သီးခြားစီ ခွဲပေးထားပါတယ်။ အကယ်၍ Service A မှာ ပြဿနာတက်ရင် Service A အတွက် သတ်မှတ်ထားတဲ့ pool ပဲ ထိခိုက်မှာဖြစ်ပြီး Service B နဲ့ C တို့ကတော့ ပုံမှန်အတိုင်း ဆက်ပြီး အလုပ်လုပ်နိုင်မှာ ဖြစ်ပါတယ်။

နောက်ထပ် ပုံစံတစ်ခုကတော့ client တစ်ခုချင်းစီအတွက် service instances တွေကို သီးခြားစီ ခွဲပေးထားတာမျိုးပါ။

![Diagram that shows multiple clients calling a single service.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/bulkhead-single-service.png)

ပုံထဲမှာဆိုရင် Client 1 က request တွေ အရမ်းပို့လို့ သူ့အတွက် သတ်မှတ်ထားတဲ့ instance ဝန်ပိသွားပေမဲ့ ကျန်တဲ့ Client 2 နဲ့ 3 တို့ကတော့ သူတို့ရဲ့ သီးခြား instance တွေကနေတစ်ဆင့် ပုံမှန်အတိုင်း သုံးလို့ရနေတာကို တွေ့ရမှာပါ။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Business Requirements:** အခန်းကဏ္ဍတွေကို ဘယ်လို ခွဲမလဲဆိုတာ ကိုယ့်ရဲ့ လုပ်ငန်းလိုအပ်ချက်အပေါ် မူတည်ပြီး သေချာ စဉ်းစားရပါမယ်။
*   **Isolation Level:** နည်းပညာအရ ဘယ်လောက်အထိ သီးခြားခွဲထုတ်နိုင်မလဲ (ဥပမာ - Virtual Machines, Containers သို့မဟုတ် Processes) ဆိုတာကို ကုန်ကျစရိတ်နဲ့ performance အပေါ် မူတည်ပြီး ရွေးချယ်ရပါမယ်။
*   **Combination:** ပိုပြီး စိတ်ချရအောင် ဒီ pattern ကို [Retry](retry-pattern.md)၊ [Circuit Breaker](circuit-breaker-pattern.md) နဲ့ [Throttling](throttling-pattern.md) pattern တွေနဲ့ တွဲပြီး သုံးသင့်ပါတယ်။
*   **Granularity:** အခန်းကဏ္ဍတွေကို ဘယ်လောက်အထိ သေးသေးမွှားမွှား ခွဲမလဲဆိုတာကိုလည်း စဉ်းစားရပါမယ် (ဥပမာ - Tenant တစ်ခုချင်းစီအတွက်လား သို့မဟုတ် အစုအဖွဲ့လိုက်လား)။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Service တစ်ခုမှာ ပြဿနာတက်ရင် system တစ်ခုလုံးကို မထိခိုက်စေချင်တဲ့အခါ။
*   အရေးကြီးတဲ့ user (Critical consumers) တွေကို သာမန် user တွေဆီကနေ သီးခြား ခွဲထုတ်ထားချင်တဲ့အခါ။
*   Cascading failure တွေ ဖြစ်မလာအောင် ကြိုတင် ကာကွယ်ချင်တဲ့အခါ။

### ဘယ်အချိန်မှာ မသုံးသင့်ဘူးလဲ?

*   Project မှာ resource တွေကို အရမ်းချွေတာသုံးရမယ့် အခြေအနေမျိုး (Bulkhead က resource ပိုသုံးရလို့ပါ)။
*   System က ရိုးရှင်းပြီး ဒီလောက်အထိ ရှုပ်ထွေးအောင် လုပ်ဖို့ မလိုအပ်တဲ့အခါ။

### Workload Design

Bulkhead pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | ဒီ pattern က fault တစ်ခု ဖြစ်လာတဲ့အခါ ကျန်တဲ့ system တွေကို မကူးစက်အောင် ကာကွယ်ပေးထားတဲ့အတွက် system တစ်ခုလုံး ပြိုလဲမသွားအောင် ကူညီပေးပါတယ်။ |
| [Security](https://learn.microsoft.com/en-us/azure/well-architected/security/checklist) | အခန်းကဏ္ဍလိုက် ခွဲခြားထားတဲ့အတွက် တစ်နေရာမှာ security breach ဖြစ်ရင်တောင် ကျန်တဲ့နေရာတွေကို သက်ရောက်မှု နည်းစေပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | သီးခြား resource pools တွေ ထားရှိတဲ့အတွက် ဝန်များတဲ့ user တွေကြောင့် တခြား user တွေရဲ့ performance ထိခိုက်မှုကို လျှော့ချပေးနိုင်ပါတယ်။ |

### Example

အောက်က Kubernetes YAML configuration ကတော့ service တစ်ခုအတွက် CPU နဲ့ Memory limit တွေကို သတ်မှတ်ပြီး သီးခြား bulkhead (container) တစ်ခုအနေနဲ့ run တဲ့ ပုံစံ ဖြစ်ပါတယ်။

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: drone-management
spec:
  containers:
  - name: drone-management-container
    image: drone-service
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "1"
```

### Related Resources
*   [Circuit Breaker pattern](circuit-breaker-pattern.md)
*   [Retry pattern](retry-pattern.md)
*   [Sidecar pattern](sidecar-pattern.md)

အချုပ်ပြောရရင် Bulkhead Pattern ဆိုတာ system ရဲ့ အစိတ်အပိုင်း တစ်ခုမှာ ပြဿနာတက်ရင် ကျန်တဲ့ အစိတ်အပိုင်းတွေကို မကူးစက်အောင် "အခန်းလိုက် ပိတ်ပင်တားဆီးပေးတဲ့" လုံခြုံရေး စနစ်တစ်ခု ဖြစ်ပါတယ်။
