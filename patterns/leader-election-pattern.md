# Leader Election Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ distributed system (နေရာအနှံ့မှာ ပြန့်နေတဲ့ system) တွေမှာ အလုပ်တွေကို စနစ်တကျ စီမံခန့်ခွဲနိုင်ဖို့အတွက် အဖွဲ့ဝင်တွေထဲက တစ်ယောက်ကို "ခေါင်းဆောင် (Leader)" အဖြစ် ရွေးချယ်တင်မြှောက်တဲ့ **Leader Election Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ပြောရရင်တော့ "အလုပ်သမားတွေ အများကြီးရှိတဲ့နေရာမှာ အလုပ်တွေ ထပ်မနေအောင်၊ တစ်ယောက်နဲ့တစ်ယောက် မနှောင့်ယှက်မိအောင် အုပ်ချုပ်ပေးမယ့် 'ခေါင်းဆောင်' တစ်ယောက်ကို မဲပေးရွေးချယ်လိုက်တာ" မျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Cloud application တွေမှာ အလုပ်တစ်ခုကို instance ပေါင်းစုံက ပြိုင်တူ လုပ်နေတတ်ပါတယ်။ ဥပမာ -
*   **Shared Resources:** Instance တွေအများကြီးက database တစ်ခုတည်းမှာရှိတဲ့ data တစ်ခုကို ပြိုင်တူ update လုပ်ဖို့ ကြိုးစားရင် data တွေ ပျက်စီးကုန်နိုင်ပါတယ်။
*   **Parallel Tasks:** ရှုပ်ထွေးတဲ့ တွက်ချက်မှုတွေကို ဝေမျှလုပ်နေတဲ့အခါ ပြီးသွားတဲ့ အဖြေတွေကို ပြန်ပေါင်းဖို့ (Aggregate လုပ်ဖို့) တစ်ယောက်ယောက်က တာဝန်ယူမှ ရပါမယ်။

ဒီနေရာမှာ instance အားလုံးက ပုံစံတူတွေ (Peers) ဖြစ်နေတဲ့အတွက် ဘယ်သူက ခေါင်းဆောင်လဲဆိုတာ သတ်မှတ်ထားတာ မရှိပါဘူး။ ခေါင်းဆောင် မရှိရင် အချင်းချင်း တိုက်မိခိုက်မိ ဖြစ်နိုင်ပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

Instance တွေထဲက တစ်ခုကို ခေါင်းဆောင်အဖြစ် ရွေးလိုက်ရပါမယ်။ အဲဒီခေါင်းဆောင်က ကျန်တဲ့သူတွေကို "မင်းက ဒါလုပ်၊ မင်းက ဟိုဟာလုပ်" ဆိုပြီး အမိန့်ပေး စီမံရမှာပါ။

![Figure 1 illustrates the functions of the BlobDistributedMutex class](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/leader-election-diagram.png)

ခေါင်းဆောင်ရွေးတဲ့အခါ အဓိက အချက်တွေကတော့ -
1.  **Race for Mutex:** လူတိုင်းက "ခေါင်းဆောင်လုပ်ခွင့် (Mutex/Lock)" ကို ရအောင် အပြိုင်အဆိုင် ကြိုးစားကြပါတယ်။ ပထမဆုံး ရတဲ့သူက ခေါင်းဆောင် ဖြစ်ပါတယ်။
2.  **Heartbeat/Monitoring:** ကျန်တဲ့သူတွေက ခေါင်းဆောင် အလုပ်လုပ်နေသေးလားဆိုတာကို အမြဲတမ်း စောင့်ကြည့် (Poll) နေရပါတယ်။
3.  **New Election:** ခေါင်းဆောင်က အလုပ်မလုပ်နိုင်တော့ရင် (ဥပမာ - Server ပျက်သွားရင် သို့မဟုတ် Network ပြတ်သွားရင်) ကျန်တဲ့သူတွေက ခေါင်းဆောင်အသစ်ကို ချက်ချင်း ပြန်ရွေးရပါတယ်။

### Strategies (ခေါင်းဆောင်ရွေးချယ်တဲ့ နည်းလမ်းများ)

*   **Shared Mutex (ဥပမာ - Azure Blob Lease):** Azure Storage ထဲက file (Blob) တစ်ခုကို သော့ခတ် (Lease) နိုင်တဲ့သူက ခေါင်းဆောင်ဖြစ်ပါတယ်။ သော့သက်တမ်းကုန်ရင် သို့မဟုတ် ခေါင်းဆောင် ပျက်သွားရင် သော့က ပြန်ပွင့်သွားပြီး တခြားသူက ခေါင်းဆောင် ပြန်လုပ်ခွင့် ရပါတယ်။
*   **Election Algorithms:** **Bully Algorithm** သို့မဟုတ် **Raft Consensus Algorithm** လိုမျိုး နာမည်ကြီး algorithm တွေကို သုံးပြီး အချင်းချင်း မဲပေးရွေးချယ်တာမျိုးပါ။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Resilience:** ခေါင်းဆောင်ရွေးတဲ့ လုပ်ငန်းစဉ်က အရမ်းခိုင်မာဖို့ လိုပါတယ်။ ခေတ္တခဏ network ပြတ်တာမျိုးကို သည်းခံနိုင်ရပါမယ်။
*   **Bottleneck:** ခေါင်းဆောင်က အလုပ်တွေ အကုန်လုပ်နေရရင် သူက system ရဲ့ bottleneck (ပုလင်းပေါက်) ဖြစ်သွားနိုင်ပါတယ်။ သူ့ရဲ့ တာဝန်က စီမံဖို့ပဲ ဖြစ်သင့်ပါတယ်။
*   **Single Point of Failure:** အကယ်၍ ခေါင်းဆောင်ရွေးဖို့ သုံးတဲ့ mutex service (ဥပမာ - Storage) သာ ပျက်သွားရင် ခေါင်းဆောင်ရွေးလို့ ရမှာ မဟုတ်တော့ပါဘူး။
*   **Autoscaling:** System က scale back လုပ်လို့ ခေါင်းဆောင် run နေတဲ့ server က ပိတ်သွားရင်လည်း ခေါင်းဆောင်အသစ် ပြန်ရွေးဖို့ လိုအပ်လာပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Distributed application တွေမှာ အလုပ်တွေကို စနစ်တကျ စီမံခန့်ခွဲဖို့ လိုအပ်တဲ့အခါ။
*   Shared resources တွေကို စနစ်တကျ access လုပ်စေချင်တဲ့အခါ။
*   ခေါင်းဆောင် တစ်ယောက်တည်းကပဲ လုပ်သင့်တဲ့ အလုပ်တွေ (ဥပမာ - Schedule tasks) ရှိနေတဲ့အခါ။

### Workload Design

Leader Election pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | Node တစ်ခု ပျက်သွားရင်တောင် အလုပ်တွေကို ခေါင်းဆောင်အသစ်ဆီ လွှဲပေးနိုင်တဲ့အတွက် system ကို ပိုမိုခိုင်မာစေပါတယ် (Self-healing)။ |

### Example (Azure Blob Lease)

Azure မှာဆိုရင် blob တစ်ခုပေါ်မှာ exclusive lock (Lease) ယူခြင်းအားဖြင့် ခေါင်းဆောင်ရွေးနိုင်ပါတယ်။ ခေါင်းဆောင်ဖြစ်တဲ့သူက အဲဒီ lease ကို သတ်မှတ်ထားတဲ့ အချိန်အတွင်းမှာ အမြဲတမ်း သက်တမ်းတိုး (Renew) နေရပါမယ်။ သူ သက်တမ်းမတိုးနိုင်တော့တာနဲ့ တခြားသူက ခေါင်းဆောင်လုပ်ဖို့ အခွင့်အရေး ရသွားမှာ ဖြစ်ပါတယ်။

### Related Resources
*   [Autoscaling Guidance](https://learn.microsoft.com/en-us/previous-versions/msp-n-p/dn589774\(v=pandp.10\))
*   [Task-based Asynchronous pattern](https://learn.microsoft.com/en-us/dotnet/standard/asynchronous-programming-patterns/task-based-asynchronous-pattern-tap)

အချုပ်ပြောရရင် Leader Election Pattern ဆိုတာ distributed system တွေမှာ ပရမ်းပတာ မဖြစ်ရလေအောင် ခေါင်းဆောင်တစ်ယောက်ကို စနစ်တကျ ရွေးချယ်ပြီး အလုပ်တွေကို အောင်မြင်စွာ ပြီးမြောက်နိုင်အောင် ကူညီပေးတဲ့ အလွန်အရေးကြီးတဲ့ နည်းဗျူဟာတစ်ခု ဖြစ်ပါတယ်။
