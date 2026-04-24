# Sharding Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ data တွေ အရမ်းများလာတဲ့အခါ database တစ်ခုတည်းမှာ မဆံ့တော့ရင် data တွေကို အပိုင်းပိုင်းခွဲပြီး database အများကြီးထဲမှာ ဖြန့်သိမ်းတဲ့ **Sharding Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ဥပမာပေးရရင် "စာကြည့်တိုက်တစ်ခုမှာ စာအုပ်တွေ အရမ်းများလာလို့ စင်တစ်ခုတည်းမှာ မဆံ့တော့ရင်၊ အက္ခရာစဉ်အလိုက် (ဥပမာ - က မှ င အထိ စင် ၁၊ စ မှ ည အထိ စင် ၂ စသဖြင့်) စင်အများကြီးခွဲပြီး သိမ်းသလိုမျိုး" ပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Cloud application တွေမှာ user တွေ အရမ်းများလာတဲ့အခါ database တစ်ခုတည်းမှာ အောက်ပါ ကန့်သတ်ချက်တွေ ကြုံရတတ်ပါတယ် -
*   **Storage Space:** Database server တစ်လုံးရဲ့ storage က အကန့်အသတ် ရှိပါတယ်။
*   **Computing Resources:** Query တွေ အများကြီး ပြိုင်တူဝင်လာရင် CPU နဲ့ Memory မလောက်တော့ဘဲ နှေးသွားပါမယ်။
*   **Network Bandwidth:** Request တွေ အများကြီးကို server တစ်လုံးတည်းက မကိုင်တွယ်နိုင်တော့ပါဘူး။
*   **Geography:** တချို့ နိုင်ငံတွေရဲ့ ဥပဒေအရ user ရဲ့ data ကို အဲဒီနိုင်ငံထဲမှာပဲ သိမ်းရတာမျိုး (Data residency) ရှိတတ်ပါတယ်။

ဒီပြဿနာတွေကို ဖြေရှင်းဖို့ server ကို အကြီးကြီးတွေ ပြောင်းလဲတာ (Vertical scaling) ကလည်း တစ်နေရာမှာ အကန့်အသတ် ရှိနေပါတယ်။ ဒါကြောင့် server အသေးလေးတွေ အများကြီးသုံးပြီး ခွဲသိမ်းတဲ့ (Horizontal scaling) ကို သုံးရတာပါ။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

Data store ကို အပိုင်းပိုင်း ခွဲလိုက်တာကို **Shard** လို့ ခေါ်ပါတယ်။ Shard တစ်ခုစီမှာ schema အတူတူပဲ ရှိပေမဲ့ သိမ်းထားတဲ့ data တွေကတော့ မတူကြပါဘူး။ Sharding လုပ်ဖို့အတွက် ဘယ် data က ဘယ် shard ထဲ ရောက်မလဲဆိုတာကို ဆုံးဖြတ်ပေးတဲ့ **Shard Key** (သို့မဟုတ် Partition Key) တစ်ခု လိုအပ်ပါတယ်။

### Sharding Strategies (ဘယ်လို ခွဲသိမ်းမလဲ?)

အဓိက ဗျူဟာ ၄ မျိုး ရှိပါတယ် -

1.  **Lookup Strategy:** ဘယ် data က ဘယ် shard မှာ ရှိလဲဆိုတဲ့ mapping table (Directory) တစ်ခု ထားရှိတာပါ။ လိုက်လျောညီထွေရှိပေမဲ့ mapping ကို အမြဲသွားကြည့်ရတဲ့အတွက် overhead အနည်းငယ် ရှိပါတယ်။
2.  **Range-based Strategy:** Data တွေကို သတ်မှတ်ထားတဲ့ range အလိုက် ခွဲတာပါ။ (ဥပမာ - Order ID ၁ ကနေ ၁၀၀၀ အထိ Shard 1)။ Range query တွေအတွက် ကောင်းပေမဲ့၊ နောက်ဆုံးရက်တွေမှာ data တွေပဲ စုနေရင် hotspot (ဝန်ပိတဲ့နေရာ) ဖြစ်နိုင်ပါတယ်။
3.  **Hash-based Strategy:** Shard key ကို hash algorithm နဲ့ တွက်ချက်ပြီး ရလာတဲ့ အဖြေအတိုင်း shard တွေကို ခွဲဝေတာပါ။ Data တွေကို အချိုးကျ ညီညီညာညာ ဖြန့်ဝေပေးနိုင်တဲ့အတွက် hotspot ဖြစ်တာကို ကာကွယ်ပေးပါတယ်။
4.  **Geographic Strategy:** User ရဲ့ တည်နေရာအပေါ် မူတည်ပြီး အနီးဆုံး region မှာ ရှိတဲ့ shard ထဲမှာ သိမ်းတာပါ။ Latency လျှော့ချဖို့နဲ့ compliance အတွက် အသုံးဝင်ပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Shard Key Selection:** Shard key ရွေးချယ်တာက အရေးကြီးဆုံးပါ။ တစ်ခါရွေးပြီးရင် ပြန်ပြင်ဖို့ အရမ်းခက်ခဲပါတယ်။ Cardinality မြင့်တဲ့ (တန်ဖိုးတွေ အများကြီးရှိတဲ့) key ကို ရွေးရပါမယ်။
*   **Rebalancing:** အချိန်ကြာလာရင် shard တစ်ခုမှာ data တွေ အရမ်းများသွားပြီး တစ်ခုမှာ နည်းနေတာမျိုး ဖြစ်နိုင်ပါတယ်။ ဒါကို ပြန်ညှိဖို့ (Resharding) က ခက်ခဲပြီး system ခေတ္တရပ်နားရတာမျိုး ရှိနိုင်ပါတယ်။
*   **Cross-shard Queries:** Shard အများကြီးက data တွေကို ပေါင်းပြီး query လုပ်တာ (ဥပမာ - Join သို့မဟုတ် Aggregate လုပ်တာ) က အရမ်းနှေးစေပြီး ရှုပ်ထွေးစေပါတယ်။ အတတ်နိုင်ဆုံး query တစ်ခုက shard တစ်ခုတည်းမှာပဲ ပြီးအောင် design လုပ်ရပါမယ်။
*   **Transactional Integrity:** Shard အချင်းချင်းကြားမှာ ACID transaction တွေ လုပ်ဖို့ ခက်ခဲပါတယ်။ များသောအားဖြင့် eventual consistency ကိုပဲ သုံးကြပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Data ပမာဏက database တစ်ခုတည်းရဲ့ capacity ထက် ကျော်လွန်နေတဲ့အခါ။
*   Transaction throughput အရမ်းများလို့ server တစ်လုံးတည်းက မနိုင်တော့တဲ့အခါ။
*   Data residency ဥပဒေတွေကို လိုက်နာဖို့ လိုအပ်တဲ့အခါ။

### Workload Design

Sharding pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | Shard တစ်ခု ပျက်သွားရင်တောင် ကျန်တဲ့ shard တွေက အလုပ်ဆက်လုပ်နိုင်တဲ့အတွက် fault isolation ကောင်းမွန်စေပါတယ်။ |
| [Cost Optimization](https://learn.microsoft.com/en-us/azure/well-architected/cost-optimization/checklist) | စျေးကြီးတဲ့ server အကြီးကြီး တစ်လုံးတည်း သုံးမယ့်အစား၊ သာမန် server အသေးလေးတွေ အများကြီး သုံးနိုင်တဲ့အတွက် စရိတ်သက်သာစေပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | ဝန်ကို ဖြန့်ဝေပေးလိုက်တဲ့အတွက် latency ကို လျှော့ချပေးပြီး throughput ကို မြှင့်တင်ပေးပါတယ်။ |

### Related Resources
*   [Index Table pattern](index-table-pattern.md)
*   [Materialized View pattern](materialized-view-pattern.md)
*   [Data partitioning guidance](https://learn.microsoft.com/en-us/azure/architecture/best-practices/data-partitioning)

အချုပ်ပြောရရင် Sharding Pattern ဆိုတာ အတိုင်းအတာမရှိ ကြီးထွားလာမယ့် (High-scale) application တွေအတွက် database ရဲ့ ကန့်သတ်ချက်တွေကို ကျော်လွှားနိုင်အောင် ကူညီပေးတဲ့ အဓိက နည်းဗျူဟာတစ်ခု ဖြစ်ပါတယ်။
