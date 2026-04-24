# Geode Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ ကမ္ဘာ့အနှံ့မှာရှိတဲ့ user တွေဆီကို latency အနည်းဆုံးနဲ့ အမြန်ဆုံး ဝန်ဆောင်မှုပေးနိုင်ဖို့အတွက် system node တွေကို နေရာအနှံ့မှာ ခွဲပြီး ချထားတဲ့ **Geode Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို "Geographical Nodes" ဆိုတဲ့ စကားလုံး ၂ ခုကို ပေါင်းပြီး **Geode** လို့ ခေါ်တာပါ။

ဒီ pattern ရဲ့ အဓိက အချက်ကတော့ "နေရာတိုင်းမှာရှိတဲ့ node တွေက တူညီတဲ့ data တွေရှိပြီး၊ ဘယ် user ရဲ့ request ကိုမဆို node တိုင်းက ဖြေရှင်းပေးနိုင်တာ (Active-active)" ပဲ ဖြစ်ပါတယ်။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Application တစ်ခုကို region တစ်ခုတည်း (ဥပမာ - US မှာပဲ) ထားမယ်ဆိုရင် အောက်ပါ ပြဿနာတွေ ရှိလာပါတယ် -
*   **Latency:** US မှာရှိတဲ့ server ကို မြန်မာနိုင်ငံက user တစ်ယောက်က လှမ်းသုံးရင် network ကြာချိန် (Latency) အရမ်းများပြီး နှေးနေပါမယ်။
*   **Availability:** အဲဒီ region တစ်ခုလုံးမှာ internet သို့မဟုတ် မီးပြတ်သွားရင် application တစ်ခုလုံး သုံးလို့မရတော့ပါဘူး။
*   **Traffic Bursts:** လူတွေ အစုလိုက်အပြုံလိုက် တစ်ပြိုင်တည်း သုံးလာရင် server တစ်ခုတည်းမှာ ဝန်ပိသွားပါမယ်။

![Geode map](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/geode.jpg)

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် ကမ္ဘာ့အနှံ့မှာ satellite deployments (Geodes) တွေ ပွားလိုက်တာပါ။ Geode တိုင်းမှာ application code ရော၊ data ရော အစုံလိုက် ပါဝင်ပါတယ်။

![Geode overview](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/geode-dist.png)

အလုပ်လုပ်ပုံမှာ အဓိက အချက် ၃ ချက် ရှိပါတယ် -
1.  **Global Load Balancer:** [Azure Front Door](https://learn.microsoft.com/en-us/azure/frontdoor) လိုမျိုး စနစ်ကို သုံးပြီး user နဲ့ အနီးဆုံး geode ဆီကို request ကို အလိုအလျောက် ပို့ပေးပါတယ်။
2.  **Self-contained Nodes:** Geode တစ်ခုချင်းစီက သီးခြားစီ ရပ်တည်နိုင်ပါတယ်။ Geode တစ်ခု ပျက်သွားရင်လည်း ကျန်တဲ့ geode တွေက ဆက်ပြီး အလုပ်လုပ်နေမှာပါ။
3.  **Geo-replicated Data:** [Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db) လိုမျိုး data store ကို သုံးပြီး geode အားလုံးမှာ data တွေက အမြဲတမ်း တူညီနေအောင် (Active-active replication) လုပ်ထားပါတယ်။ ဒါကြောင့် ဘယ် geode ဆီ request ရောက်ရောက် အဖြေက အတူတူပဲ ဖြစ်နေမှာပါ။

### Differences from Deployment Stamps (Deployment Stamps နဲ့ ဘာကွာသလဲ?)

[Deployment Stamps Pattern](deployment-stamps-pattern.md) မှာက stamp တစ်ခုချင်းစီက user အစုအဖွဲ့ တစ်ခုစီကိုပဲ တာဝန်ယူတာပါ။ ဥပမာ - Stamp A က User 1 ကိုပဲ သိတယ်၊ User 2 ရဲ့ data က Stamp B မှာပဲ ရှိတယ်။ ဒါပေမဲ့ **Geode** မှာတော့ node တိုင်းက user အားလုံးရဲ့ data ကို သိနေပြီး ဘယ်သူ့ကိုမဆို ဝန်ဆောင်မှု ပေးနိုင်တာ ဖြစ်ပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Data Consistency:** Geode တွေအားလုံးမှာ data တွေ တူညီနေဖို့ (Sync ဖြစ်ဖို့) စနစ်တကျ လုပ်ဆောင်ရပါတယ်။ Azure Cosmos DB လိုမျိုး multi-region write support တဲ့ database တွေ သုံးဖို့ လိုအပ်ပါတယ်။
*   **Cost:** Region ပေါင်းစုံမှာ resources တွေ အများကြီး ချထားရတဲ့အတွက် ကုန်ကျစရိတ် ပိုများနိုင်ပါတယ်။ ဒါကို သက်သာစေဖို့ [Azure Functions](https://azure.microsoft.com/services/functions) လိုမျိုး Serverless နည်းပညာတွေကို သုံးနိုင်ပါတယ်။
*   **DevOps:** နေရာအနှံ့မှာ တူညီတဲ့ code တွေ၊ infrastructure တွေ ချထားဖို့အတွက် automated deployment (IaC) က မရှိမဖြစ် လိုအပ်ပါတယ်။
*   **Monitoring:** Requests တွေက နေရာအနှံ့မှာ ပြန့်နေတဲ့အတွက် တစ်နေရာတည်းကနေ စနစ်တကျ စောင့်ကြည့်နိုင်မယ့် (Centralized monitoring) စနစ် လိုအပ်ပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   ကမ္ဘာအနှံ့မှာ user တွေရှိပြီး latency ကို အနည်းဆုံး ဖြစ်စေချင်တဲ့အခါ။
*   Extreme availability လိုအပ်တဲ့ (Region တစ်ခုမက ပျက်သွားရင်တောင် ဆက်ပြီး run နေရမယ့်) system တွေအတွက်။
*   High-scale platform တွေ တည်ဆောက်တဲ့အခါ။

### Workload Design

Geode pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | Data replication နဲ့ active-active design ကြောင့် regional outages ဖြစ်လာရင်တောင် system က မရပ်တန့်ဘဲ ဆက်အလုပ်လုပ်နိုင်ပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | User နဲ့ အနီးဆုံးနေရာကနေ ဝန်ဆောင်မှုပေးတဲ့အတွက် latency နည်းပါးပြီး ပိုမိုမြန်ဆန်စေပါတယ်။ |

### Related Resources
*   [Deployment Stamps pattern](deployment-stamps-pattern.md)
*   [Gateway Routing pattern](gateway-routing-pattern.md)

အချုပ်ပြောရရင် Geode Pattern ဆိုတာ ကမ္ဘာ့အနှံ့မှာရှိတဲ့ user တိုင်းအတွက် အမြန်ဆုံးနဲ့ အစိတ်ချရဆုံးသော cloud application တွေကို တည်ဆောက်ရာမှာ အသုံးအများဆုံးနဲ့ အစွမ်းထက်ဆုံးသော နည်းဗျူဟာတစ်ခု ဖြစ်ပါတယ်။
