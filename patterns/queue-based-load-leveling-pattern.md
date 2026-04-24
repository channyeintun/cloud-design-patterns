# Queue-Based Load Leveling Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ application ဆီကို traffic တွေ အစုလိုက်အပြုံလိုက် ရုတ်တရက် ရောက်လာတဲ့အခါ backend service တွေ ဝန်မပိသွားအောင် queue တစ်ခုခံပြီး ထိန်းညှိပေးတဲ့ **Queue-Based Load Leveling Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ပြောရရင်တော့ "နာမည်ကြီး ဆိုင်တစ်ဆိုင်မှာ လူတွေ အများကြီး ပြိုင်တူတိုးမဝယ်နိုင်အောင် အပြင်မှာ တန်းစီခိုင်း (Queue) ထားပြီး၊ ဆိုင်ထဲက လူတွေကတော့ သူတို့ လုပ်နိုင်တဲ့နှုန်းအတိုင်း တစ်ယောက်ချင်းစီကို ရောင်းပေးသလိုမျိုး" ပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Cloud ပေါ်မှာ run နေတဲ့ service တွေဆီကို requests တွေက အမြဲတမ်း တပြေးညီ ရောက်လာတာ မဟုတ်ပါဘူး။ တစ်ခါတလေမှာ requests တွေက ရုတ်တရက် အရမ်းများသွားနိုင်ပါတယ် (Peak loads)။
*   **Overwhelming Service:** Request တွေ အရမ်းများရင် database သို့မဟုတ် backend service က တုံ့ပြန်ဖို့ နှေးသွားမယ်၊ ဒါမှမဟုတ် လုံးဝ ပျက် (Crash) သွားနိုင်ပါတယ်။
*   **Timeouts:** Service က နှေးသွားရင် request ပို့တဲ့သူ (Task) က အကြာကြီး စောင့်ရပြီး timeout ဖြစ်သွားပါလိမ့်မယ်။
*   **Cost Efficiency:** Peak load ကို ကိုင်တွယ်နိုင်ဖို့အတွက် server တွေကို အမြဲတမ်း အကြီးကြီးတွေ ငှားထားရင် စရိတ် အရမ်းများပါမယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် task နဲ့ service ကြားမှာ message queue တစ်ခု ခံလိုက်တာပါ။

![Figure 1 - Using a queue to level the load on a service](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/queue-based-load-leveling-pattern.png)

အလုပ်လုပ်ပုံကတော့ -
1.  **Asynchronous Communication:** Task က အလုပ်တစ်ခု လုပ်ခိုင်းချင်ရင် backend ဆီ တိုက်ရိုက်မသွားတော့ဘဲ queue ထဲကို message ပို့လိုက်ပါတယ်။ ပြီးရင် သူက သူ့အလုပ်သူ ဆက်လုပ်ပါတယ်။
2.  **Buffer:** Queue က message တွေကို သိမ်းထားပေးတဲ့ buffer အနေနဲ့ အလုပ်လုပ်ပါတယ်။ Request တွေ ဘယ်လောက်ပဲ များများ queue က လက်ခံထားပေးပါတယ်။
3.  **Processing at own pace:** Backend service က queue ထဲကနေ message တွေကို တစ်ခုချင်းစီ ဆွဲထုတ်ပြီး သူ လုပ်နိုင်တဲ့နှုန်း (Rate) အတိုင်း အေးအေးဆေးဆေး လုပ်ဆောင်ပါတယ်။

### Advantages (အားသာချက်များ)

*   **Maximizes Availability:** Backend service ခေတ္တခဏ ပျက်နေရင်တောင် task က queue ထဲကို message ဆက်ပို့လို့ ရနေတဲ့အတွက် system တစ်ခုလုံး ရပ်မသွားပါဘူး။
*   **Scalability:** Queue ရော၊ Service ရောကို လိုအပ်သလို ခွဲပြီး scale လုပ်နိုင်ပါတယ်။
*   **Cost Optimization:** Peak load အတွက် server အကြီးကြီးတွေ မလိုတော့ဘဲ၊ ပျမ်းမျှ load (Average load) အတွက်ပဲ server တွေကို ပြင်ဆင်ထားရင် ရတဲ့အတွက် စရိတ်သက်သာစေပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **One-way Communication:** Queue က ပုံမှန်အားဖြင့် တစ်ဖက်သတ် ပို့တာပါ။ အကယ်၍ task က ချက်ချင်း အဖြေပြန်လိုချင်တာမျိုး (Synchronous) ဆိုရင် ဒီ pattern က မကိုက်ညီပါဘူး။
*   **Lagging Behind:** Requests တွေက ပုံမှန်ထက် ပိုများနေရင် queue ထဲမှာ အလုပ်တွေ ပုံနေပြီး အဖြေရဖို့ ကြာနိုင်ပါတယ်။
*   **Data Loss:** Queue က ပျက်သွားရင် သို့မဟုတ် storage ပြည့်သွားရင် message တွေ ပျောက်သွားနိုင်ပါတယ်။ ဒါကြောင့် persistence ကောင်းတဲ့ queue (ဥပမာ - Azure Service Bus) ကို သုံးသင့်ပါတယ်။
*   **Logic Redesign:** တိုက်ရိုက်ချိတ်ဆက်ရာကနေ queue သုံးတဲ့ စနစ်ကို ပြောင်းတဲ့အခါ application code တွေမှာ အပြောင်းအလဲ အနည်းငယ် လုပ်ဖို့ လိုအပ်နိုင်ပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Backend service က ရုတ်တရက် ဝန်ပိသွားနိုင်တဲ့ requests တွေကို လက်ခံရရှိနေတဲ့အခါ။
*   အဖြေကို ချက်ချင်းမရလည်း ဖြစ်တဲ့ (Asynchronous) အလုပ်တွေအတွက်။
*   Resource တွေကို အကျိုးရှိရှိ သုံးပြီး စရိတ်လျှော့ချချင်တဲ့အခါ။

### Workload Design

Queue-Based Load Leveling pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | Traffic တွေ ရုတ်တရက် များလာတာကို ခံနိုင်ရည်ရှိစေပြီး (Resilience)၊ backend error တွေကနေ system တစ်ခုလုံးကို ကာကွယ်ပေးပါတယ်။ |
| [Cost Optimization](https://learn.microsoft.com/en-us/azure/well-architected/cost-optimization/checklist) | Peak load အတွက် overprovision လုပ်စရာ မလိုတော့တဲ့အတွက် စရိတ်ကို ထိထိရောက်ရောက် လျှော့ချပေးပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | Intake (လက်ခံမှု) နဲ့ Processing (လုပ်ဆောင်မှု) ကို ခွဲထုတ်လိုက်တဲ့အတွက် system throughput ကို ပိုမို ကောင်းမွန်စေပါတယ်။ |

### Example

Web app တစ်ခုကနေ database ထဲကို data တွေ ပြိုင်တူ အများကြီး ရေးဖို့ ကြိုးစားရင် database က ဝန်မခံနိုင်ဘဲ timeout ဖြစ်နိုင်ပါတယ်။ ဒါကို ဖြေရှင်းဖို့ကြားထဲမှာ queue တစ်ခုခံပြီး Azure Functions နဲ့ queue ထဲက data တွေကို database ထဲ တဖြည်းဖြည်းချင်း ထည့်ခိုင်းတာမျိုး လုပ်နိုင်ပါတယ်။

![Figure 3 - Using a queue and a function app to level the load](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/queue-based-load-leveling-function.png)

### Related Resources
*   [Competing Consumers pattern](competing-consumers-pattern.md)
*   [Throttling pattern](throttling-pattern.md)
*   [Web-Queue-Worker architecture style](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/web-queue-worker)

အချုပ်ပြောရရင် Queue-Based Load Leveling Pattern ဆိုတာ cloud application တွေမှာ မငြိမ်မသက်ဖြစ်နေတဲ့ requests တွေကို စနစ်တကျ ထိန်းညှိပေးခြင်းအားဖြင့် system ရဲ့ တည်ငြိမ်မှုနဲ့ စွမ်းဆောင်ရည်ကို မြှင့်တင်ပေးတဲ့ အလွန်ထိရောက်တဲ့ နည်းလမ်းတစ်ခု ဖြစ်ပါတယ်။
