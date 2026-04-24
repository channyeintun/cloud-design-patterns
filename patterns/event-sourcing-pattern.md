# Event Sourcing Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ data ရဲ့ လက်ရှိ အခြေအနေ (State) ကိုပဲ သိမ်းမယ့်အစား ဖြစ်ပျက်ခဲ့တဲ့ အဖြစ်အပျက် (Events) တွေ အားလုံးကို အစဉ်လိုက် မှတ်တမ်းတင်ထားတဲ့ **Event Sourcing Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ဥပမာပေးရရင် "ဘဏ်စာအုပ် (Bank Statement) ထဲမှာ နောက်ဆုံး လက်ကျန်ငွေ ဘယ်လောက်ရှိလဲဆိုတာထက်၊ ငွေဘယ်နေ့က ဘယ်လောက်ထုတ်တယ်၊ ဘယ်နေ့က ဘယ်လောက်သွင်းတယ်ဆိုတဲ့ မှတ်တမ်းတွေကို အကုန်သိမ်းထားတာ" မျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

ပုံမှန် CRUD model (Create, Read, Update, Delete) မှာဆိုရင် ကျွန်တော်တို့က data ရဲ့ နောက်ဆုံး state ကိုပဲ database ထဲမှာ update လုပ်လေ့ရှိပါတယ်။ ဥပမာ - User ရဲ့ address ပြောင်းသွားရင် အဟောင်းပေါ်မှာ အသစ်နဲ့ ထပ်ရေး (Overwrite) လိုက်တာမျိုးပေါ့။ ဒါက ရိုးရှင်းပေမဲ့ ပြဿနာအချို့ ရှိနိုင်ပါတယ် -

*   **Auditability:** အရင်က address က ဘာလဲ? ဘယ်အချိန်မှာ ပြောင်းသွားတာလဲ? ဆိုတဲ့ သမိုင်းကြောင်းကို မသိနိုင်တော့ပါဘူး (သီးခြား audit log မထားရင်ပေါ့)။
*   **Write Contention:** Data တစ်ခုတည်းကို လူအများကြီးက ပြိုင်တူ update လုပ်ဖို့ ကြိုးစားရင် database မှာ lock မိပြီး system နှေးသွားနိုင်ပါတယ်။
*   **Performance:** ရှုပ်ထွေးတဲ့ data တွေကို update လုပ်တဲ့အခါတိုင်း database ဆီမှာ load များစေပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

Event Sourcing မှာတော့ data ကို တိုက်ရိုက် update မလုပ်တော့ပါဘူး။ အဲဒီအစား ဖြစ်ပျက်သမျှ actions တွေကို **Event** တစ်ခုချင်းစီအနေနဲ့ **Append-only store** ထဲမှာ အစဉ်လိုက် သိမ်းသွားပါတယ်။

![Diagram that shows an overview and example of the Event Sourcing pattern.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/event-sourcing-overview.svg)

အလုပ်လုပ်ပုံ အဆင့်ဆင့်:
1.  **Events Recording:** အလုပ်တစ်ခုလုပ်တိုင်း (ဥပမာ - `AddedItemToOrder`, `OrderCanceled`) အဲဒီ event ကို event store ထဲ ထည့်လိုက်ပါတယ်။ ဒီ store က data အဟောင်းကို ဘယ်တော့မှ မဖျက်ပါဘူး။
2.  **Rehydration:** Application က လက်ရှိ state (ဥပမာ - Order ထဲမှာ ပစ္စည်းစုစုပေါင်း ဘယ်နှစ်ခု ရှိလဲ) ကို သိချင်ရင် event store ထဲက events တွေကို ပြန်ပြီး replay လုပ် (ပြန်ပေါင်းကြည့်) ရပါတယ်။ ဒါကို **Rehydration** လို့ ခေါ်ပါတယ်။
3.  **Materialized Views:** Events တွေ အရမ်းများလာရင် replay လုပ်ရတာ ကြာနိုင်ပါတယ်။ ဒါကြောင့် query လုပ်ဖို့ သက်သက်အတွက် optimized ဖြစ်တဲ့ view တွေကို ကြိုပြီး ဆောက်ထားလေ့ ရှိပါတယ် (ဥပမာ - [CQRS Pattern](cqrs-pattern.md) နဲ့ တွဲသုံးတာမျိုးပေါ့)။

### Advantages (အားသာချက်များ)

*   **Full Audit Trail:** System မှာ ဖြစ်ပျက်သမျှ အကုန်လုံးကို အချိန်နဲ့တပြေးညီ မှတ်တမ်းတင်ထားပြီးသား ဖြစ်လို့ audit လုပ်ရတာ အရမ်းလွယ်ပါတယ်။
*   **High Write Throughput:** Data အဟောင်းကို update လုပ်စရာမလိုဘဲ နောက်ဆုံးမှာ append ပဲ လုပ်ရတာဖြစ်လို့ write performance အရမ်းကောင်းပါတယ်။ Lock မိတာမျိုးလည်း မရှိသလောက် နည်းပါးပါတယ်။
*   **Temporal Query:** အတိတ်က တစ်ချိန်ချိန် (ဥပမာ - လွန်ခဲ့တဲ့ ၂ လက) system ရဲ့ state က ဘယ်လိုရှိလဲဆိုတာကို events တွေ ပြန်ကြည့်ပြီး အလွယ်တကူ သိနိုင်ပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Eventual Consistency:** Read model တွေကို update လုပ်ဖို့ အချိန်အနည်းငယ် ကြာနိုင်တဲ့အတွက် data အသစ်က ချက်ချင်း ပေါ်မလာနိုင်တာမျိုး (Eventually consistent) ဖြစ်နိုင်ပါတယ်။
*   **Versioning:** Event store ထဲက data တွေက အမြဲတမ်း ရှိနေမှာ ဖြစ်လို့ code ပြောင်းသွားရင်လည်း အရင်က event ပုံစံအဟောင်းတွေကိုပါ support ပေးနိုင်အောင် (Upcasting) လုပ်ထားရပါမယ်။
*   **Snapshots:** Events တွေ ထောင်နဲ့ချီ ရှိနေရင် rehydration လုပ်ရတာ နှေးလာပါမယ်။ ဒါကို ဖြေရှင်းဖို့အတွက် အလုပ် ၁၀၀ ပြီးတိုင်း state တစ်ခုကို snapshot ရိုက်ပြီး သိမ်းထားတတ်ကြပါတယ်။
*   **Right to be Forgotten (GDPR):** Data တွေကို မဖျက်ရဘူးဆိုတဲ့ pattern ဖြစ်လို့ user က သူ့ data ကို ဖျက်ခိုင်းတဲ့အခါ (ဥပမာ - GDPR အရ) အခက်အခဲ ရှိနိုင်ပါတယ်။ ဒါကို ဖြေရှင်းဖို့ sensitive data တွေကို encrypt လုပ်ပြီး သိမ်းတာမျိုး၊ ဖျက်ချင်ရင် အဲဒီ key ကို ဖျက်လိုက်တာမျိုး (Crypto-shredding) လုပ်ရပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Data ရဲ့ သမိုင်းကြောင်း (History) နဲ့ audit trail က အရမ်းအရေးကြီးတဲ့အခါ (ဥပမာ - ဘဏ္ဍာရေး စနစ်များ)။
*   Data update လုပ်တဲ့နှုန်း အရမ်းများပြီး database locking ပြဿနာတွေကို ရှောင်ချင်တဲ့အခါ။
*   ရှုပ်ထွေးတဲ့ လုပ်ငန်းစဉ် (Complex business logic) တွေကို Capturing intent လုပ်ချင်တဲ့အခါ။

### Workload Design

Event Sourcing pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | ဖြစ်ပျက်သမျှ actions အားလုံးကို သိမ်းထားတဲ့အတွက် system ပျက်သွားရင်တောင် events တွေကို ပြန်သုံးပြီး state ကို အမှန်အတိုင်း ပြန်ဆောက်နိုင်ပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | Append-only operation တွေက database locking ကို ရှောင်ရှားနိုင်တဲ့အတွက် write performance ကို သိသိသာသာ မြင့်တက်စေပါတယ်။ |

### Example

Conference တစ်ခုမှာ လူပေါင်း ၁၀၀ ဘိုကင်တင်လို့ ရတယ် ဆိုပါစို့။
*   **CRUD နည်းလမ်း:** Database ထဲမှာ `AvailableSeats = 100` လို့ ထားမယ်။ လူတစ်ယောက် ဘိုကင်တင်တိုင်း အဲဒီနံပါတ်ကို လိုက်လျှော့မယ်။ လူအများကြီး ပြိုင်တူ လုပ်ရင် database မှာ ဝန်ပိပါမယ်။
*   **Event Sourcing နည်းလမ်း:** `SeatsReserved`, `SeatsCanceled` ဆိုတဲ့ events တွေကိုပဲ သိမ်းမယ်။ လက်ရှိ ဘယ်နှစ်ယောက်စာ ကျန်လဲ သိချင်ရင် events အားလုံးကို ပေါင်းကြည့်မယ်။

![Diagram that shows how to use event sourcing to capture information about seat reservations in a conference management system.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/event-sourcing-example.svg)

### Related Resources
*   [CQRS pattern](cqrs-pattern.md)
*   [Materialized View pattern](materialized-view-pattern.md)
*   [Compensating Transaction pattern](compensating-transaction-pattern.md)

အချုပ်ပြောရရင် Event Sourcing Pattern ဆိုတာ data တွေရဲ့ အပြောင်းအလဲတိုင်းကို တန်ဖိုးထားပြီး မှတ်တမ်းတင်ထားခြင်းအားဖြင့် ပိုမိုခိုင်မာ၊ စိတ်ချရပြီး သမိုင်းကြောင်းကို ပြန်လှန်ကြည့်ရှုနိုင်တဲ့ system တွေကို တည်ဆောက်နိုင်စေပါတယ်။
