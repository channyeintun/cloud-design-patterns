# Edge Workload Configuration Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ စက်ရုံတွေ သို့မဟုတ် လုပ်ငန်းခွင်တွေမှာရှိတဲ့ စက်ပစ္စည်း (Devices) တွေရဲ့ configuration တွေကို အဝေးကနေ (Cloud ကနေ) စနစ်တကျ စီမံခန့်ခွဲနိုင်ဖို့အတွက် သုံးတဲ့ **Edge Workload Configuration Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ပြောရရင်တော့ "နေရာအနှံ့မှာရှိတဲ့ စက်တွေကို သူတို့နဲ့ကိုက်ညီမယ့် setting တွေကို cloud ကနေ လှမ်းပြီး ထိန်းချုပ်ပေးတဲ့" ပုံစံမျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

ကုန်ထုတ်လုပ်ငန်း (Manufacturing) တွေမှာ စက်ပစ္စည်းမျိုးစုံ၊ protocols မျိုးစုံ ရှိတတ်ပါတယ်။ အဲဒီ စက်တွေပေါ်မှာ run နေတဲ့ software တွေကို setting ပြောင်းချင်တဲ့အခါ ပြဿနာတွေ ရှိလာပါတယ် -
*   **Device Variety:** စက်တစ်ခုနဲ့တစ်ခုက configuration ပုံစံ မတူကြပါဘူး။
*   **Daily Updates:** တချို့ လုပ်ငန်းတွေမှာ configuration ကို တစ်နေ့ကို တစ်ခါထက်မက ပြောင်းရတာမျိုး ရှိပါတယ်။
*   **Offline Requirement:** Cloud နဲ့ internet ခေတ္တပြတ်တောက်သွားရင်တောင် စက်တွေက ဆက်ပြီး အလုပ်လုပ်နိုင်ရပါမယ် (Offline access)။
*   **Scale:** စက်တွေ ထောင်နဲ့ချီ ရှိလာတဲ့အခါ ဒါတွေကို တစ်ခုချင်းစီ လိုက်လုပ်ဖို့ မဖြစ်နိုင်တော့ပါဘူး။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် configuration ကို layers လိုက် ခွဲခြားပြီး စီမံခန့်ခွဲရပါမယ်။

![Diagram of the layers that characterize workload configurations: software source, C I / C D pipelines, cloud tenant, and edge location.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/edge-workload-configuration-1.png)

အလုပ်လုပ်ပုံမှာ အဓိက အချက်တွေကတော့ -
1.  **Centralized Cloud View:** Configuration အားလုံးကို cloud ပေါ်မှာ တစုတစည်းတည်း ကြည့်နိုင်ရပါမယ်။
2.  **Offline Cache:** Edge နေရာ (စက်ရုံထဲ) မှာ configuration တွေကို offline အနေနဲ့ သိမ်းထားနိုင်ရပါမယ်။ ဒါမှ internet ပြတ်ရင်လည်း အလုပ်ဆက်လုပ်နိုင်မှာပါ။
3.  **Auditing:** ဘယ်သူက ဘာကို ပြောင်းလိုက်လဲဆိုတာကို သေချာ မှတ်တမ်းတင်ထားရပါမယ်။

### Variations (ဘယ်လို ပုံစံတွေနဲ့ သုံးကြသလဲ?)

ဒီ pattern မှာ အဓိကအားဖြင့် ပုံစံ ၂ မျိုး ရှိပါတယ် -

#### 1. External Configuration Controller
Configuration တွေကို cloud ကနေ edge ဆီကို "တွန်းပို့" (Push) ပေးတဲ့ ပုံစံပါ။ [Azure IoT Edge](https://azure.microsoft.com/services/iot-edge) မှာဆိုရင် **Module Twins** ကို သုံးပြီး configuration တွေကို လှမ်းပို့လေ့ ရှိပါတယ်။

![Diagram of the architecture for the external configuration controller variation.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/edge-workload-configuration-2.png)

#### 2. Internal Configuration Provider
Edge ပေါ်က workload ကိုယ်တိုင်က cloud ဆီကနေ configuration တွေကို "လှမ်းယူ" (Pull) တဲ့ ပုံစံပါ။ ဒါကိုတော့ workload ထဲမှာ configuration provider code တွေ ရေးပြီး implement လုပ်ရပါတယ်။

![Diagram of the architecture for the internal configuration provider variation.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/edge-workload-configuration-3.png)

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Offline Edits:** Internet မရှိတဲ့အချိန်မှာ edge မှာ configuration ပြောင်းလိုက်ရင် cloud နဲ့ ပြန်ချိတ်တဲ့အခါ conflict တွေ ဖြစ်နိုင်ပါတယ်။ ဒါကို ဘယ်လို ဖြေရှင်းမလဲဆိုတာ စဉ်းစားထားရပါမယ်။
*   **Security:** Edge မှာ authentication လုပ်ဖို့အတွက် cloud service (ဥပမာ - Microsoft Entra ID) ကို အမြဲ မချိတ်နိုင်တဲ့အခါ ဘယ်လိုလုပ်မလဲဆိုတာ သတိထားရပါမယ်။
*   **Observability:** Configuration မှားသွားရင် စက်တွေ ရပ်သွားနိုင်ပါတယ်။ ဒါကြောင့် error တွေ တက်လာရင် configuration change ကြောင့်လားဆိုတာကို dashboard တွေမှာ တွဲပြီး ကြည့်နိုင်အောင် လုပ်ထားသင့်ပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Software ကို redeploy လုပ်စရာမလိုဘဲ runtime မှာ configuration တွေကို ခဏခဏ ပြောင်းချင်တဲ့အခါ။
*   Internet အမြဲတမ်း မရနိုင်တဲ့ edge ပတ်ဝန်းကျင်တွေမှာ စက်တွေကို စီမံချင်တဲ့အခါ။
*   စက်ရုံတွေမှာ OPC Publisher လိုမျိုး စက်ပစ္စည်းတွေဆီက data ယူတဲ့ အလုပ်တွေ လုပ်တဲ့အခါ။

### Example (IoT Edge Implementation)

Azure IoT Edge မှာဆိုရင် [Azure Cosmos DB](https://azure.microsoft.com/services/cosmos-db) မှာ configuration တွေကို သိမ်းထားပြီး [Azure IoT Hub](https://azure.microsoft.com/services/iot-hub) ကနေတစ်ဆင့် စက်တွေဆီ လှမ်းပို့ပါတယ်။ စက်ဘက်က configuration လက်ခံရရှိပြီး အလုပ်လုပ်ပြီဆိုမှ IoT Hub ဆီကို "အောင်မြင်ကြောင်း" ပြန်ပို့ပေးတဲ့ ပုံစံမျိုးနဲ့ အလုပ်လုပ်ပါတယ်။

![Diagram of the architecture for the I o T Edge-based variation.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/edge-workload-configuration-4.png)

### Related Resources
*   [External Configuration Store pattern](external-configuration-store-pattern.md)

အချုပ်ပြောရရင် Edge Workload Configuration Pattern ဆိုတာ မြေပြင်မှာရှိတဲ့ စက်ကိရိယာပေါင်းစုံကို cloud ကနေ စနစ်တကျနဲ့ စိတ်ချလက်ချ ထိန်းချုပ်မောင်းနှင်နိုင်အောင် ကူညီပေးတဲ့ အလွန်အရေးကြီးတဲ့ pattern တစ်ခု ဖြစ်ပါတယ်။
