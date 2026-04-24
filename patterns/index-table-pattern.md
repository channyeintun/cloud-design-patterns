# Index Table Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ database ထဲက data တွေကို အမြန်ရှာလို့ရအောင် မူရင်း table အပြင် နောက်ထပ် Index (မာတိကာ) table လေးတွေ ခွဲဆောက်ထားတဲ့ **Index Table Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ပြောရရင်တော့ "စာအုပ်တစ်အုပ်မှာ ကိုယ်ရှာချင်တဲ့ စာလုံးကို စာမျက်နှာတိုင်း လိုက်လှန်မဖတ်ဘဲ၊ အနောက်က အညွှန်း (Index) မှာ အရင်ကြည့်ပြီး ဘယ်စာမျက်နှာမှာ ရှိလဲဆိုတာကို ချက်ချင်း သွားဖတ်တာ" မျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Database အများစု (အထူးသဖြင့် NoSQL store တွေ) မှာ data တွေကို **Primary Key** တစ်ခုတည်းနဲ့ပဲ စနစ်တကျ သိမ်းထားလေ့ရှိပါတယ်။ ဥပမာ - Customer ID ကို primary key အဖြစ် သုံးပြီး Customer Table တစ်ခု ဆောက်ထားတယ် ဆိုပါစို့။

![Figure 1 - Customer information organized by the primary key (Customer ID)](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/index-table-figure-1.png)

Customer ID ကို သိရင်တော့ data ကို အမြန်ရှာလို့ ရပါတယ်။ ဒါပေမဲ့ Customer ID မဟုတ်ဘဲ "ရန်ကုန်မှာ နေတဲ့ customer တွေ အကုန်ပြပါ" ဆိုတဲ့ Query မျိုး (Town နဲ့ ရှာတာမျိုး) လုပ်ချင်ရင် database က table ထဲက data အားလုံးကို တစ်ခုချင်းစီ လိုက်စစ်ရပါတော့မယ် (Full scan)။ ဒါက data များလာရင် အရမ်းကို နှေးသွားပါလိမ့်မယ်။

Relational database (SQL) တွေမှာတော့ **Secondary Index** ဆိုတာ ပါဝင်ပြီးသား ဖြစ်ပေမဲ့၊ cloud မှာသုံးတဲ့ တချို့ NoSQL stores (ဥပမာ - Azure Storage Table) တွေမှာတော့ ဒီ feature မပါတတ်ပါဘူး။ ဒါကြောင့် ကိုယ်တိုင် manual လုပ်ဖို့ လိုအပ်လာပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် ကိုယ်ခဏခဏ ရှာလေ့ရှိတဲ့ field (ဥပမာ - Town) ကို key အဖြစ် သုံးပြီး နောက်ထပ် Index Table တစ်ခုကို သီးခြား ဆောက်လိုက်တာပါ။ ဒီနေရာမှာ နည်းလမ်း ၃ မျိုး ရှိပါတယ် -

#### ၁။ Complete Denormalization (Data အကုန် မိတ္တူကူးခြင်း)
Index table ထဲမှာ မူရင်း data အားလုံးကိုပါ တစ်ခါတည်း မိတ္တူကူးပြီး သိမ်းထားတာပါ။ ရှာရတာ အရမ်းမြန်ပေမဲ့ storage ဝန်ပိသလို၊ မူရင်း data ပြောင်းရင် index table မှာပါ လိုက်ပြင်ရလို့ လက်ဝင်ပါတယ်။

![Figure 2 - Data is duplicated in each index table](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/index-table-figure-2.png)

#### ၂။ Normalized Index (မူရင်း Primary Key ကိုပဲ သိမ်းခြင်း)
Index table မှာ ရှာချင်တဲ့ field (Town) နဲ့ မူရင်း Primary Key (Customer ID) ကိုပဲ တွဲသိမ်းထားတာပါ။ ရှာတဲ့အခါ ၂ ဆင့် လုပ်ရပါမယ် (အရင်ဆုံး Town နဲ့ရှာပြီး Customer ID ကို ယူမယ်၊ ပြီးမှ အဲဒီ ID နဲ့ မူရင်း table မှာ data သွားဖတ်မယ်)။ Storage သက်သာပေမဲ့ ဖတ်ရတာ ၂ ခါ ဖြစ်သွားပါတယ်။

![Figure 3 - Data is referenced by each index table](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/index-table-figure-3.png)

#### ၃။ Partially Normalized (ခဏခဏ သုံးတဲ့ data လေးတွေပဲ တွဲသိမ်းခြင်း)
အပေါ်က နည်းလမ်း ၂ ခုကို ပေါင်းထားတာပါ။ Primary Key အပြင် ခဏခဏ ပြချင်တဲ့ fields လေးတွေ (ဥပမာ - နာမည်) ကိုပါ index table ထဲမှာ တစ်ခါတည်း ထည့်သိမ်းထားတာ ဖြစ်ပါတယ်။

![Figure 4 - Commonly accessed data is duplicated in each index table](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/index-table-figure-4.png)

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Maintenance Overhead:** မူရင်း data မှာ update တစ်ခု လုပ်တိုင်း index tables အားလုံးမှာပါ လိုက်ပြီး update လုပ်ပေးရပါမယ်။ ဒါကြောင့် data က ခဏခဏ ပြောင်းနေရင် (Volatile ဖြစ်ရင်) ဒီ pattern က မကိုက်ညီပါဘူး။
*   **Consistency:** မူရင်း table နဲ့ index table ကြားမှာ data တွေ တူညီနေဖို့ (Eventual consistency) ကို သေချာ ကိုင်တွယ်ရပါမယ်။ ဥပမာ - [Queue-based Load Leveling](queue-based-load-leveling-pattern.md) ကို သုံးပြီး နောက်ကွယ်မှာ အလုပ်လုပ်ခိုင်းတာမျိုးပေါ့။
*   **Cost:** Table တွေ အများကြီး ပွားဆောက်ရတဲ့အတွက် storage cost ပိုများနိုင်ပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Primary Key မဟုတ်တဲ့ တခြား fields တွေနဲ့ ခဏခဏ ရှာဖို့ (Query လုပ်ဖို့) လိုအပ်တဲ့အခါ။
*   Database က secondary index ကို support မပေးတဲ့အခါ။
*   Query performance ကို အမြင့်ဆုံး ရချင်တဲ့အခါ။

### Workload Design

Index Table pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | Sharding သို့မဟုတ် partitioning လုပ်ထားတဲ့ data တွေဆီကို လမ်းညွှန်ပေးတဲ့ lookup process အနေနဲ့ သုံးနိုင်ပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | Data ရှာဖွေရတာကို သိသိသာသာ မြန်ဆန်စေပြီး partitioning လုပ်ငန်းစဉ်တွေကို ပိုမို ထိရောက်စေပါတယ်။ |

### Example (Azure Storage Tables)

Azure Storage Table မှာဆိုရင် Partition Key နဲ့ Row Key ပဲ ရှိပါတယ်။ ရုပ်ရှင်ကားတွေကို အမျိုးအစား (Genre) နဲ့ သိမ်းထားတယ် ဆိုပါစို့။ အကယ်၍ မင်းသားနာမည် (Actor) နဲ့ ရှာချင်ရင် Actor ကို Partition Key အဖြစ် သုံးပြီး နောက်ထပ် Index Table တစ်ခု ဆောက်ရပါမယ်။

![Figure 8 - Actor partitions acting as index tables for movie data](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/index-table-figure-8.png)

### Related Resources
*   [Sharding pattern](sharding-pattern.md)
*   [Materialized View pattern](materialized-view-pattern.md)

အချုပ်ပြောရရင် Index Table Pattern ဆိုတာ database ထဲမှာ data တွေ အလွယ်တကူနဲ့ အမြန်ဆုံး ရှာဖွေနိုင်အောင် manual နည်းလမ်းနဲ့ မာတိကာဇယားတွေ ဖန်တီးပေးခြင်းအားဖြင့် application ရဲ့ performance ကို မြှင့်တင်ပေးတဲ့ နည်းလမ်းကောင်းတစ်ခု ဖြစ်ပါတယ်။
