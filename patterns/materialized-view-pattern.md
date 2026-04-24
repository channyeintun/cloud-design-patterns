# Materialized View Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ database ထဲက data တွေက query လုပ်ဖို့ အဆင်မပြေတဲ့အခါ၊ query လုပ်ရလွယ်ကူပြီး မြန်ဆန်မယ့် ပုံစံတစ်ခုနဲ့ ကြိုတင်ပြင်ဆင် သိမ်းဆည်းထားတဲ့ **Materialized View Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ပြောရရင်တော့ "ဟင်းချက်တဲ့အခါ ဟင်းချက်ပစ္စည်းတွေကို တစ်ခုချင်းစီ လိုက်လှီးနေမယ့်အစား၊ ဟင်းတစ်ခွက်စာအတွက် လိုအပ်တာတွေကို ကြိုတင်လှီးဖြတ် (Prepopulated) ပြင်ဆင်ထားသလိုမျိုး" ပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Data သိမ်းတဲ့အခါ ကျွန်တော်တို့က data size သက်သာဖို့နဲ့ data တွေ မရောထွေးဖို့ (Normalization) ကိုပဲ အဓိကထားလေ့ရှိပါတယ်။ ဒါပေမဲ့ ဖတ်တဲ့အခါကျရင်တော့ ပြဿနာရှိလာပါတယ် -
*   **Complex Queries:** Table တွေအများကြီးကို Join ရတာ၊ စုစုပေါင်း ရှာရတာတွေက အရမ်းရှုပ်ထွေးပြီး နှေးကွေးပါတယ်။
*   **NoSQL Aggregation:** NoSQL database တွေမှာ join လုပ်ရတာ ခက်ခဲတဲ့အတွက် data တွေအကုန်လုံးကို ဆွဲထုတ်ပြီးမှ application code ထဲမှာ ပြန်ပေါင်းနေရတာက performance ကို ထိခိုက်စေပါတယ်။
*   **Resource Consumption:** User တိုင်းက ရှုပ်ထွေးတဲ့ query တွေကို ခဏခဏ run နေရင် database ဆီမှာ load အရမ်းများသွားပါမယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် query ရဲ့ ရလဒ်ကို ကြိုတင်တွက်ချက်ပြီး table တစ်ခု (View) အနေနဲ့ သိမ်းထားလိုက်တာပါ။ အဲဒီ view ကို **Materialized View** လို့ ခေါ်ပါတယ်။

![Figure 1 shows an example of how the Materialized View pattern might be used](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/materialized-view-pattern-diagram.png)

အလုပ်လုပ်ပုံမှာ အဓိက အချက်တွေကတော့ -
1.  **Prepopulated View:** ဖတ်ချင်တဲ့ ပုံစံအတိုင်း data တွေကို ကြိုတင် စုစည်းထားပါတယ်။
2.  **Specialized Cache:** ဒီ view က မူရင်း data ကနေ အချိန်မရွေး ပြန်ဆောက်လို့ရတဲ့အတွက် "အထူးပြုလုပ်ထားတဲ့ cache" တစ်ခုလိုပါပဲ။
3.  **Automatic Update:** မူရင်း data ပြောင်းသွားရင် view မှာလည်း လိုက်ပြောင်းအောင် (Event-driven သို့မဟုတ် Scheduled task နဲ့) လုပ်ရပါမယ်။

### Advantages (အားသာချက်များ)

*   **Fast Querying:** Table တွေ အများကြီး join စရာမလိုဘဲ view တစ်ခုတည်းကနေ ဖတ်လိုက်ရုံနဲ့ အဖြေရတဲ့အတွက် အရမ်းမြန်ပါတယ်။
*   **Simplified Client:** Application code ကနေ ရှုပ်ထွေးတဲ့ logic တွေ ရေးစရာ မလိုတော့ပါဘူး။
*   **Cross-store Bridge:** မတူညီတဲ့ database တွေက data တွေကို ပေါင်းပြီး view တစ်ခုတည်းမှာ ပြထားနိုင်ပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Data Consistency:** မူရင်း data ပြောင်းပြီးပြီးချင်း view မှာ ချက်ချင်း မပေါ်သေးတာမျိုး (Eventual consistency) ဖြစ်နိုင်ပါတယ်။
*   **Storage Cost:** Data တွေကို နောက်တစ်နေရာမှာ ထပ်သိမ်းရတာဖြစ်လို့ storage space ပိုကုန်ပါတယ်။ Query တွေ အရမ်းများရင် view တွေလည်း အရမ်းများလာပြီး စရိတ်တက်နိုင်ပါတယ်။
*   **Update Overhead:** မူရင်း data က ခဏခဏ ပြောင်းနေရင် (ဥပမာ - တစ်စက္ကန့်ကို အကြိမ် ၁၀၀၀) view ကို လိုက်ပြင်နေရတာက system ကို ဝန်ပိစေနိုင်ပါတယ်။
*   **Disposable Nature:** View က ပျက်သွားရင်လည်း မူရင်း data ကနေ ပြန်ဆောက်လို့ ရတယ်ဆိုတာ မမေ့ပါနဲ့။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Query တွေက အရမ်းရှုပ်ထွေးနေပြီး performance နှေးနေတဲ့အခါ။
*   Microservices တွေကြားက data တွေကို ပေါင်းပြီး ပြချင်တဲ့အခါ။
*   Security အရ မူရင်း data တွေကို အကုန်မပြချင်ဘဲ လိုအပ်တဲ့ အပိုင်းလေးတွေကိုပဲ ထုတ်ပြချင်တဲ့အခါ။
*   Dashboard တွေ၊ Report တွေအတွက် data တွေကို ကြိုတင် စုစည်းထားချင်တဲ့အခါ။

### Workload Design

Materialized View pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | ရှုပ်ထွေးတဲ့ တွက်ချက်မှုတွေကို requests တိုင်းမှာ ထပ်ခါထပ်ခါ မလုပ်ရတော့တဲ့အတွက် resource သုံးစွဲမှုကို လျှော့ချပေးပြီး မြန်ဆန်စေပါတယ်။ |

### Example (Sales Summary)

Order, Product နဲ့ Customer table တွေက data တွေကို ပေါင်းပြီး "ဘယ်ပစ္စည်းက စုစုပေါင်း ဘယ်လောက်ဖိုး ရောင်းရလဲ" ဆိုတဲ့ report တစ်ခုကို နေ့တိုင်းပြချင်တယ် ဆိုပါစို့။ ဒါကို query ခဏခဏ မောင်းမယ့်အစား ညတိုင်း (သို့မဟုတ် order တစ်ခုတက်တိုင်း) materialized view တစ်ခုထဲမှာ စုပေါင်းပြီး သိမ်းထားလိုက်တာက ပိုပြီး ထိရောက်ပါတယ်။

![Figure 2: Using the Materialized View pattern to generate a summary of sales](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/materialized-view-summary-diagram.png)

### Related Resources
*   [CQRS pattern](cqrs-pattern.md)
*   [Event Sourcing pattern](event-sourcing-pattern.md)
*   [Index Table pattern](index-table-pattern.md)

အချုပ်ပြောရရင် Materialized View Pattern ဆိုတာ ဖတ်ရခက်တဲ့ data တွေကို ဖတ်ရလွယ်အောင် ကြိုတင်ပြင်ဆင်ပေးခြင်းအားဖြင့် user experience ကို ပိုမိုမြန်ဆန် ချောမွေ့စေမယ့် အလွန်ကောင်းမွန်တဲ့ နည်းလမ်းတစ်ခု ဖြစ်ပါတယ်။
