# Anti-corruption Layer Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ system အသစ်နဲ့ အဟောင်းကြားမှာ data တွေ၊ architecture တွေ မရှုပ်ထွေးသွားအောင် ကာကွယ်ပေးတဲ့ **Anti-corruption Layer Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို ရိုးရိုးရှင်းရှင်း ပြောရရင်တော့ မတူညီတဲ့ system နှစ်ခုကြားမှာ "ဘာသာပြန်" ပေးမယ့် ကြားခံ layer (Façade သို့မဟုတ် Adapter) တစ်ခု ထားရှိတာပါ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

ကျွန်တော်တို့ application အဟောင်းကနေ အသစ်တစ်ခုကို ပြောင်းလဲတဲ့အခါ (Migration) အကုန်လုံးကို တစ်ပြိုင်တည်း ပြောင်းဖို့ဆိုတာ မလွယ်ပါဘူး။ အဲဒီအခါမှာ application အသစ်ကနေ application အဟောင်းထဲက data တွေ ဒါမှမဟုတ် features တွေကို လှမ်းသုံးနေရဦးမှာ ဖြစ်ပါတယ်။

ဒါပေမဲ့ ပြဿနာက application အဟောင်းတွေမှာ data schemas တွေက ရှုပ်ထွေးနေတာ၊ API တွေက ခေတ်မမီတော့တာမျိုးတွေ ရှိတတ်ပါတယ်။ အဲဒီ application အဟောင်းနဲ့ တိုက်ရိုက် ချိတ်ဆက်လိုက်ရင် application အသစ်ရဲ့ design ကလည်း application အဟောင်းရဲ့ ပုံစံအတိုင်း လိုက်ဖြစ်သွားပြီး "ညစ်ညမ်း" (Corrupt) သွားတတ်ပါတယ်။ အဲဒီအခါမှာ application အသစ်က သန့်သန့်ရှင်းရှင်းနဲ့ ကောင်းကောင်းမွန်မွန် design ဆွဲထားတာမျိုး မဖြစ်နိုင်တော့ဘဲ နဂိုရှိပြီးသား system အဟောင်းရဲ့ ကန့်သတ်ချက်တွေအောက် ရောက်သွားတတ်ပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် system နှစ်ခုကြားမှာ **Anti-corruption Layer** တစ်ခု ခံထားလိုက်တာပါ။ အဲဒီ layer က system တစ်ခုနဲ့တစ်ခုကြားမှာ communication တွေကို ဘာသာပြန်ပေးပါလိမ့်မယ်။

![Diagram of the Anti-Corruption Layer pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/anti-corruption-layer.png)

အပေါ်က ပုံမှာဆိုရင် Subsystem A ကနေ Subsystem B ကို လှမ်းခေါ်တဲ့အခါ Anti-corruption layer ကနေတစ်ဆင့် သွားပါတယ်။ Subsystem A အနေနဲ့ သူနဲ့ကိုက်ညီတဲ့ data model ကိုပဲ သုံးပြီး လှမ်းခေါ်မယ်၊ Anti-corruption layer ကနေမှ Subsystem B နားလည်တဲ့ ပုံစံမျိုးဖြစ်အောင် ပြောင်းလဲပေးသွားမှာပါ။ ဒီနည်းလမ်းအားဖြင့်:
*   Subsystem A ရဲ့ design ကို Subsystem B က လာပြီး မလွှမ်းမိုးနိုင်တော့ဘူး။
*   System နှစ်ခုလုံးက သူတို့ရဲ့ ကိုယ်ပိုင် နည်းပညာတွေ၊ model တွေကိုပဲ ဆက်သုံးလို့ရမယ်။
*   ဒီ layer ကို application ထဲက component တစ်ခုအနေနဲ့ဖြစ်စေ၊ သီးခြား service တစ်ခုအနေနဲ့ဖြစ်စေ တည်ဆောက်နိုင်ပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Latency:** ဘာသာပြန်ပေးတဲ့ layer တစ်ခု ခံထားတဲ့အတွက် request တွေက အချိန်အနည်းငယ် ပိုကြာနိုင်ပါတယ်။
*   **Maintenance:** ဒါက ထပ်တိုးလာတဲ့ service တစ်ခု ဖြစ်တဲ့အတွက် စောင့်ကြည့်ဖို့နဲ့ ထိန်းသိမ်းဖို့ (Management & Maintenance) လိုအပ်ပါတယ်။
*   **Scalability:** ဒီ layer က load တွေ အများကြီးကို ခံနိုင်ရည်ရှိအောင် ဘယ်လို scale လုပ်မလဲဆိုတာ စဉ်းစားရပါမယ်။
*   **Integration:** ကိုယ့်ရဲ့ monitoring စနစ်တွေ၊ release process တွေနဲ့ ဒီ layer ကို ဘယ်လို ချိတ်ဆက်မလဲဆိုတာ သေချာ စီစဉ်ရပါမယ်။
*   **Consistency:** System နှစ်ခုကြားမှာ data တွေ မှန်ကန်နေဖို့ (Consistency) ကိုလည်း သေချာ စောင့်ကြည့်ရပါမယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   System တစ်ခုလုံးကို အဆင့်လိုက် ပြောင်းလဲနေတဲ့အချိန် (Migration stage) မှာ system အသစ်နဲ့ အဟောင်းကို ဆက်လက် ချိတ်ဆက်ထားချင်တဲ့အခါ။
*   မတူညီတဲ့ architecture တွေ၊ semantics တွေ ရှိတဲ့ subsystem နှစ်ခု ဒါမှမဟုတ် နှစ်ခုထက်ပိုတဲ့ system တွေကြားမှာ communication လုပ်ဖို့ လိုအပ်တဲ့အခါ။

### ဘယ်အချိန်မှာ မသုံးသင့်ဘူးလဲ?

*   System နှစ်ခုကြားမှာ semantics ပိုင်းဆိုင်ရာ ကွာခြားချက်တွေ သိပ်မရှိဘူးဆိုရင်တော့ ဒီ pattern က မလိုအပ်ဘဲ ပိုပြီး ရှုပ်ထွေးသွားစေနိုင်ပါတယ်။

### Workload Design

Anti-corruption Layer pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Operational Excellence](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/checklist) | ဒီ pattern က မတူညီတဲ့ subsystems တွေကြားမှာ architecture ရော data model ပါ မရောထွေးသွားအောင် ခွဲခြားပေးထားတဲ့အတွက် system တစ်ခုချင်းစီကို သီးခြားစီ စီမံခန့်ခွဲရတာ ပိုပြီး လွယ်ကူစေပါတယ်။ |

### Related Resources
*   [Strangler Fig pattern](strangler-fig-pattern.md)
*   [Messaging Bridge pattern](messaging-bridge-pattern.md)

အချုပ်ပြောရရင်တော့ Anti-corruption Layer ဆိုတာ system အသစ်ရဲ့ ကောင်းမွန်တဲ့ design ကို system အဟောင်းရဲ့ ချို့ယွင်းချက်တွေကနေ ကာကွယ်ပေးတဲ့ "ဒိုင်းလွှား" တစ်ခုပါပဲ။
