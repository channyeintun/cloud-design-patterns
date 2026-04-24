# Throttling Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ application တစ်ခုက resources တွေကို သုံးစွဲတဲ့အခါ သတ်မှတ်ထားတဲ့ ကန့်သတ်ချက် (Limit) ထက် မကျော်လွန်အောင် ထိန်းချုပ်ပေးတဲ့ **Throttling Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ပြောရရင်တော့ "ရေပိုက်တစ်ခုမှာ ရေတွေ အရမ်းအများကြီး ထွက်မလာအောင် ဘားတံ (Valve) နဲ့ ထိန်းထားသလိုမျိုး၊ ဒါမှမဟုတ် ဘူဖေး (Buffet) စားသောက်ဆိုင်မှာ လူတွေ အများကြီး ပြိုင်တူတိုးမဝင်နိုင်အောင် တံခါးမှာ တစ်ယောက်ချင်းစီပဲ လွှတ်ပေးသလိုမျိုး" ပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Cloud application တွေမှာ user အရေအတွက်က အမြဲတမ်း ပြောင်းလဲနေပါတယ်။ တစ်ခါတလေမှာ requests တွေက ရုတ်တရက် အရမ်းများလာနိုင်ပါတယ် (Spikes)။
*   **Resource Exhaustion:** Requests တွေ အရမ်းများရင် server ရဲ့ CPU, Memory သို့မဟုတ် bandwidth တွေ ကုန်သွားပြီး system တစ်ခုလုံး ပျက် (Crash) သွားနိုင်ပါတယ်။
*   **Noisy Neighbor:** Multitenant system တွေမှာ user တစ်ယောက်က requests တွေ အရမ်းပို့နေရင် တခြား user တွေအတွက်ပါ နှေးသွားနိုင်ပါတယ်။
*   **Cost Management:** အကန့်အသတ်မရှိ သုံးခွင့်ပေးထားရင် cloud စရိတ်တွေ အရမ်းများသွားနိုင်ပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် system က resource သုံးစွဲမှုကို အမြဲ စောင့်ကြည့်နေပြီး၊ သတ်မှတ်ထားတဲ့ limit ထက် ကျော်လာရင် requests တွေကို စတင် ထိန်းချုပ် (Throttle) ရပါမယ်။

အဓိက နည်းဗျူဟာတွေကတော့ -
1.  **Rejecting Requests:** User တစ်ယောက်က ၁ စက္ကန့်မှာ n ကြိမ်ထက် ပိုပို့ရင် "အခု ခေတ္တ အလုပ်မလုပ်နိုင်သေးပါ" (HTTP 429 - Too Many Requests) ဆိုပြီး ငြင်းလိုက်တာပါ။
2.  **Degrading Functionality:** System ဝန်ပိနေရင် အရေးမကြီးတဲ့ functions တွေကို ခေတ္တ ပိတ်ထားတာ သို့မဟုတ် အရည်အသွေး လျှော့ချလိုက်တာပါ။ (ဥပမာ - ဗီဒီယိုကို resolution လျှော့ချလိုက်တာ)။
3.  **Deferring Operations:** ဦးစားပေးနိမ့်တဲ့ အလုပ်တွေကို ခေတ္တ ရပ်ဆိုင်းထားပြီး၊ ဝန်နည်းသွားမှ ပြန်လုပ်တာပါ။ ဒါကို [Priority Queue pattern](priority-queue-pattern.md) နဲ့ တွဲသုံးနိုင်ပါတယ်။

![Figure 1 - Graph showing resource use against time for applications running on behalf of three users.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/throttling-resource-utilization.png)

### Throttling and Autoscaling

Throttling နဲ့ Autoscaling ကို တွဲသုံးလေ့ရှိပါတယ်။
*   Requests တွေ များလာရင် system က server အသစ်တွေ ထပ်တိုးဖို့ လုပ်ဆောင်ပါတယ် (Autoscaling)။
*   ဒါပေမဲ့ server အသစ်တွေ တက်မလာခင် ကြားကာလ (Window of time) မှာ system ပျက်မသွားအောင် throttling နဲ့ ခေတ္တ ထိန်းထားပေးရတာ ဖြစ်ပါတယ်။

![Figure 2 - Graph showing the effects of combining throttling with autoscaling](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/throttling-autoscaling.png)

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Architectural Decision:** Throttling ကို system ရဲ့ အစောပိုင်း design ကတည်းက ထည့်သွင်းစဉ်းစားရပါမယ်။ နောက်မှ လိုက်ထည့်ဖို့ ခက်ခဲပါတယ်။
*   **Proper Error Codes:** User ကို ငြင်းတဲ့အခါ HTTP 429 သို့မဟုတ် HTTP 503 error code တွေနဲ့အတူ `Retry-After` header ကိုပါ ထည့်ပေးသင့်ပါတယ်။ ဒါမှ user ဘက်က ဘယ်လောက်ကြာရင် ပြန်ကြိုးစားရမလဲဆိုတာ သိမှာပါ။
*   **Dynamic Configuration:** Throttling limits တွေကို application ကို ပြန် deploy လုပ်စရာမလိုဘဲ runtime မှာ တင် ပြောင်းလဲနိုင်အောင် လုပ်ထားသင့်ပါတယ်။ ([External Configuration Store pattern](external-configuration-store-pattern.md) ကို သုံးနိုင်ပါတယ်)။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   System ရဲ့ Service Level Objectives (SLOs) ကို အမြဲတမ်း ပြည့်မီစေချင်တဲ့အခါ။
*   User တစ်ယောက်တည်းက resources တွေကို အကုန်ယူသုံးသွားတာမျိုး (Monopolizing) ကို ကာကွယ်ချင်တဲ့အခါ။
*   ရုတ်တရက် များလာတဲ့ traffic spikes တွေကို ကိုင်တွယ်ချင်တဲ့အခါ။

### Workload Design

Throttling pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | Resource exhaustion ကြောင့် ဖြစ်တဲ့ system crash တွေကို ကာကွယ်ပေးပြီး system ကို အမြဲ အသက်ဝင်နေစေပါတယ်။ |
| [Security](https://learn.microsoft.com/en-us/azure/well-architected/security/checklist) | Automated attacks (ဥပမာ - DoS attacks) တွေကြောင့် system ဝန်ပိသွားတာကို ကာကွယ်ပေးပါတယ်။ |
| [Cost Optimization](https://learn.microsoft.com/en-us/azure/well-architected/cost-optimization/checklist) | Resource သုံးစွဲမှုကို upper bound (အမြင့်ဆုံး ကန့်သတ်ချက်) သတ်မှတ်ပေးနိုင်တဲ့အတွက် cloud စရိတ်ကို ထိန်းချုပ်ပေးပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | Traffic တွေ အရမ်းများတဲ့အခါ ပိတ်ဆို့မှု (Congestion) မဖြစ်အောင် ကြိုတင် ကာကွယ်ပေးပါတယ်။ |

### Related Resources
*   [Queue-based Load Leveling pattern](queue-based-load-leveling-pattern.md)
*   [Priority Queue pattern](priority-queue-pattern.md)
*   [External Configuration Store pattern](external-configuration-store-pattern.md)

အချုပ်ပြောရရင် Throttling Pattern ဆိုတာ cloud application တွေမှာ resources တွေကို အချိုးကျကျနဲ့ အကျိုးရှိရှိ သုံးစွဲစေပြီး၊ ဘယ်လို အခြေအနေမျိုးမှာမဆို system ကို တည်ငြိမ်စွာနဲ့ ဆက်လက် လည်ပတ်နိုင်အောင် ကူညီပေးတဲ့ မရှိမဖြစ် နည်းဗျူဟာတစ်ခု ဖြစ်ပါတယ်။
