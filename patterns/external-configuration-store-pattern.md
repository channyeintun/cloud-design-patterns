# External Configuration Store Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ application ရဲ့ configuration setting တွေကို code တွေနဲ့အတူ ရောမထားဘဲ အပြင်မှာ သီးသန့်ခွဲထုတ်ပြီး စုစည်းသိမ်းဆည်းထားတဲ့ **External Configuration Store Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ပြောရရင်တော့ "အိမ်ရဲ့ မီးခလုတ်တွေကို နံရံတိုင်းမှာ လိုက်မထားဘဲ၊ control board တစ်ခုတည်းမှာပဲ စုထားပြီး အလွယ်တကူ ထိန်းချုပ်တာ" မျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Application အများစုမှာ configuration တွေ (ဥပမာ - Database connection strings, API keys, UI settings) ကို code ထဲမှာ သို့မဟုတ် local file တွေမှာ ထည့်လေ့ရှိပါတယ်။ ဒါက အောက်ပါ အခက်အခဲတွေ ရှိလာနိုင်ပါတယ် -
*   **Redeployment Downtime:** Setting တစ်ခု ပြောင်းချင်တိုင်း application ကို တစ်ခါ redeploy လုပ်ရတတ်ပါတယ်။ ဒါက system ကို ခဏရပ်တန့်သွားစေပါတယ်။
*   **Shared Settings:** Application အများကြီး (ဥပမာ - Microservices) မှာ တူညီတဲ့ setting တွေ သုံးနေရရင် တစ်နေရာစီမှာ လိုက်ပြင်ရတာ လက်ဝင်လှပါတယ်။
*   **Version Management:** Setting တွေရဲ့ သမိုင်းကြောင်း (History) ကို သိဖို့ ခက်သလို၊ မှားသွားရင်လည်း အရင် setting အဟောင်းဆီ ပြန်သွားဖို့ (Rollback) မလွယ်ပါဘူး။
*   **Security:** Sensitive ဖြစ်တဲ့ keys တွေကို local file တွေမှာ သိမ်းထားတာက လုံခြုံရေးအရ စိုးရိမ်ရပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာတွေကို ဖြေရှင်းဖို့ configuration တွေကို အပြင်က သီးခြား storage တစ်ခု (ဥပမာ - Azure App Configuration သို့မဟုတ် Centralized DB) မှာ သွားသိမ်းလိုက်တာပါ။

![An overview of the External Configuration Store pattern with optional local cache](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/external-configuration-store-overview.png)

အလုပ်လုပ်ပုံမှာ အဓိက အချက်တွေကတော့ -
1.  **Centralized Store:** Setting အားလုံးကို တစ်နေရာတည်းမှာ သိမ်းထားပါတယ်။
2.  **Interface:** Application ကနေ အဲဒီ setting တွေကို လှမ်းဖတ်နိုင်ဖို့ လွယ်ကူတဲ့ interface (API) ရှိရပါမယ်။
3.  **Caching:** Setting တွေကို ခဏခဏ လှမ်းဖတ်နေရရင် system နှေးနိုင်တဲ့အတွက် local မှာ ခေတ္တသိမ်းထားတဲ့ (Caching) စနစ်ကို သုံးနိုင်ပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Performance & Availability:** Configuration store သာ ဒေါင်းသွားရင် application စတက်တဲ့အခါ ပြဿနာရှိနိုင်ပါတယ်။ ဒါကြောင့် high availability ရှိတဲ့ store ကို ရွေးချယ်ဖို့ လိုအပ်ပါတယ်။
*   **Fallback Logic:** Configuration store ကို ချိတ်လို့မရတဲ့ အခြေအနေမျိုးအတွက် default settings တွေ သို့မဟုတ် နောက်ဆုံးသိထားတဲ့ settings တွေကို local မှာ အရန်ထားရှိသင့်ပါတယ်။
*   **Security & Access Control:** ဘယ်သူတွေက configuration တွေကို ပြင်ခွင့်ရှိလဲ၊ ဘယ်သူတွေက ဖတ်ခွင့်ရှိလဲဆိုတာကို သေချာ ကန့်သတ်ထားရပါမယ် (Authentication/Authorization)။
*   **Dynamic Updates:** Configuration ပြောင်းလိုက်တာနဲ့ application က ချက်ချင်း သိရှိပြီး update ဖြစ်သွားအောင် (ဥပမာ - Refresh policy) လုပ်ထားနိုင်ရင် redeploy လုပ်စရာ မလိုတော့ပါဘူး။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Application instances အများကြီးမှာ configuration တွေကို တူညီအောင် ထားချင်တဲ့အခါ။
*   Application ကို redeploy လုပ်စရာမလိုဘဲ runtime မှာ setting တွေကို ပြောင်းလဲချင်တဲ့အခါ။
*   Feature flags တွေကို သုံးပြီး feature အသစ်တွေကို အဖွင့်အပိတ် လုပ်ချင်တဲ့အခါ။
*   အဖွဲ့အစည်းတစ်ခုလုံးအတွက် standard configuration စနစ်တစ်ခု ထားရှိချင်တဲ့အခါ။

### Workload Design

External Configuration Store pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Operational Excellence](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/checklist) | Configuration တွေကို code ကနေ ခွဲထုတ်လိုက်တဲ့အတွက် environment-specific settings တွေကို စီမံရလွယ်ကူစေပြီး safe deployment (feature flags) တွေကို လုပ်ဆောင်နိုင်စေပါတယ်။ |

### Example (Azure App Configuration)

Azure မှာဆိုရင် [Azure App Configuration](https://learn.microsoft.com/en-us/azure/azure-app-configuration/overview) ကို သုံးပြီး ဒီ pattern ကို implement လုပ်လေ့ရှိပါတယ်။ သူက key-value pairs တွေကို သိမ်းပေးနိုင်သလို၊ snapshots တွေ ရိုက်ထားနိုင်တဲ့အတွက် လိုအပ်ရင် အရင် setting အဟောင်းဆီ ချက်ချင်း ပြန်သွားနိုင်ပါတယ်။

**C# Code Example (Custom Provider):**
```csharp
public interface ISettingsStore
{
    Task<ETag> GetVersionAsync(); // Setting ပြောင်းမပြောင်း စစ်ဖို့
    Task<Dictionary<string, string>> FindAllAsync(); // Setting အားလုံးယူဖို့
}
```

### Related Resources
*   [Feature management overview](https://learn.microsoft.com/en-us/azure/azure-app-configuration/concept-feature-management)
*   [Cache-Aside pattern](cache-aside-pattern.md)

အချုပ်ပြောရရင် External Configuration Store Pattern ဆိုတာ application ရဲ့ configuration တွေကို ပိုပြီး ပျော့ပြောင်းစေ၊ စီမံရလွယ်ကူစေပြီး လုံခြုံမှုရှိအောင် ကူညီပေးတဲ့ အလွန်အသုံးဝင်တဲ့ နည်းဗျူဟာတစ်ခု ဖြစ်ပါတယ်။
