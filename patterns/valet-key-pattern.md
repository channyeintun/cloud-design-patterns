# Valet Key Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ user တစ်ယောက်ကို resource တစ်ခု (ဥပမာ - cloud storage ထဲက ဖိုင်) ဆီကို တိုက်ရိုက် သွားရောက် သုံးစွဲနိုင်အောင် အချိန်အကန့်အသတ်နဲ့ သီးခြားသော့ (Token) တစ်ခု ထုတ်ပေးတဲ့ **Valet Key Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ဥပမာပေးရရင် "ဟိုတယ်တစ်ခုမှာ ကိုယ့်ရဲ့ကားကို ပါကင်ထိုးခိုင်းဖို့အတွက် ကားသော့အစစ်ကြီးကို မပေးဘဲ၊ ပါကင်ထိုးဖို့အတွက်ပဲ သုံးလို့ရတဲ့ သီးခြားသော့ (Valet Key) လေးတစ်ခုကိုပဲ ဝန်ထမ်းကို ပေးလိုက်သလိုမျိုး" ပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Application တွေမှာ user တွေက ဖိုင်တွေ upload တင်တာ သို့မဟုတ် download ဆွဲတာတွေ လုပ်လေ့ရှိပါတယ်။
*   **Wasted Resources:** ဖိုင်တွေကို application server ကနေတဆင့် ပေးပို့နေရရင် (Proxying) server ရဲ့ CPU, Memory နဲ့ bandwidth တွေ အလဟဿ ဖြစ်ကုန်ပါတယ်။ အထူးသဖြင့် ဖိုင်အကြီးကြီးတွေဆိုရင် server က ဝန်ပိသွားပါလိမ့်မယ်။
*   **Security Risk:** User ကို storage ရဲ့ မူရင်း password (Credential) ပေးလိုက်ဖို့ကလည်း လုံးဝ မဖြစ်နိုင်တဲ့ အရာပါ။ password ပေးလိုက်ရင် သူက တခြားဖိုင်တွေကိုပါ လျှောက်ကြည့်တာ သို့မဟုတ် ဖျက်ပစ်တာတွေ လုပ်နိုင်သွားပါတယ်။
*   **Scalability:** User တွေ အရမ်းများလာရင် server က data transfer အလုပ်တွေပဲ လုပ်နေရလို့ တခြား business logic တွေ မလုပ်နိုင်တော့ပါဘူး။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် user ကို storage ဆီ တိုက်ရိုက်သွားခိုင်းပါမယ်။ ဒါပေမဲ့ storage ရဲ့ credential အစစ်ကို မပေးဘဲ အချိန်အကန့်အသတ်နဲ့ သတ်မှတ်ထားတဲ့ အလုပ်ပဲ လုပ်လို့ရတဲ့ **Token** (Valet Key) တစ်ခုကို application ကနေ ထုတ်ပေးလိုက်တာပါ။

![Diagram of a typical valet key pattern workflow.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/valet-key-pattern.png)

အလုပ်လုပ်ပုံ အဆင့်ဆင့် -
1.  User က application ဆီမှာ "ကျွန်တော် ဖိုင်တစ်ခု တင်ချင်ပါတယ်" လို့ တောင်းဆိုပါတယ်။
2.  Application က user က ဘယ်သူလဲဆိုတာ စစ်ဆေးပြီး (Authentication/Authorization)၊ စိတ်ချရပြီဆိုမှ storage service ဆီကနေ token တစ်ခု တောင်းပေးပါတယ်။
3.  အဲဒီ token ထဲမှာ -
    *   **Scope:** ဘယ်ဖိုင်ကိုပဲ ကိုင်တွယ်လို့ ရမလဲ။
    *   **Permission:** ဖတ်ရုံပဲလား (Read-only) သို့မဟုတ် ရေးလို့ရလား (Write-only)။
    *   **Time Limit:** ဘယ်နှမိနစ်အတွင်းပဲ သုံးလို့ရမလဲ။
4.  User က ရလာတဲ့ token (URL) ကို သုံးပြီး storage ဆီကို တိုက်ရိုက်သွားပြီး အလုပ်လုပ်ပါတယ်။

### Advantages (အားသာချက်များ)

*   **Maximizes Performance:** Application server က data transfer ဝန်ထုပ်ဝန်ပိုးကနေ ကင်းဝေးသွားတဲ့အတွက် ပိုမြန်လာပါတယ်။
*   **Cost Optimization:** Data transfer စရိတ်တွေကို လျှော့ချပေးပြီး server resources တွေကို အကျိုးရှိရှိ သုံးစေပါတယ်။
*   **Granular Security:** User ကို သူလုပ်ရမယ့် အလုပ်အတွက်ပဲ သီးခြားခွင့်ပြုချက် ပေးထားတဲ့အတွက် security ပိုကောင်းပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Token Validity Period:** Token သက်တမ်းကို တိုတိုပဲ ထားသင့်ပါတယ်။ သက်တမ်းရှည်ရင် token ပေါက်ကြားသွားတဲ့အခါ အန္တရာယ် ရှိပါတယ်။ ဒါပေမဲ့ ဖိုင်အကြီးကြီးတွေအတွက်ဆိုရင်တော့ အလုပ်ပြီးတဲ့အထိ သက်တမ်း ရှိနေဖို့ လိုပါတယ်။
*   **Data Validation:** User က storage ထဲကို data တွေ တိုက်ရိုက်ထည့်လိုက်တဲ့အတွက်၊ အဲဒီ data တွေက အန္တရာယ် ရှိမရှိ (ဥပမာ - Malware) ကို နောက်ကွယ်မှာ ပြန်စစ်ဖို့ လိုအပ်နိုင်ပါတယ်။
*   **Auditing:** User က storage ဆီ တိုက်ရိုက်သွားတဲ့အတွက် ဘယ်သူ ဘာလုပ်သွားလဲဆိုတာ သိဖို့ storage ရဲ့ log တွေကို သေချာ စောင့်ကြည့်ရပါမယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   User တွေက ဖိုင်အကြီးကြီးတွေကို ခဏခဏ upload/download လုပ်တဲ့အခါ။
*   Application server ရဲ့ ဝန်ကို လျှော့ချပြီး hosting စရိတ် သက်သာချင်တဲ့အခါ။
*   Cloud-hosted storage သို့မဟုတ် queues တွေကို သုံးစွဲတဲ့အခါ။

### Workload Design

Valet Key pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Security](https://learn.microsoft.com/en-us/azure/well-architected/security/checklist) | Credential အစစ်တွေကို မပေးဘဲ အချိန်နဲ့ scope ကန့်သတ်ထားတဲ့ tokens တွေကို သုံးတဲ့အတွက် identity management ပိုင်းမှာ ပိုမို လုံခြုံစေပါတယ်။ |
| [Cost Optimization](https://learn.microsoft.com/en-us/azure/well-architected/cost-optimization/checklist) | Server က proxy လုပ်ရတဲ့ ဝန်ကို လျှော့ချပေးတဲ့အတွက် server အကြီးကြီးတွေ မလိုတော့ဘဲ စရိတ်သက်သာစေပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | ကြားခံ server မပါဘဲ user နဲ့ storage တိုက်ရိုက် ချိတ်ဆက်တဲ့အတွက် performance သိသိသာသာ ပိုကောင်းလာပါတယ်။ |

### Real-world Example (Azure)

Azure မှာဆိုရင် [Shared Access Signatures (SAS)](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview) ကို သုံးပြီး ဒီ pattern ကို အလွယ်တကူ implement လုပ်နိုင်ပါတယ်။ Azure Functions နဲ့ တွဲသုံးပြီး user က တောင်းဆိုတဲ့အခါ SAS token ထုတ်ပေးတဲ့ API မျိုး တည်ဆောက်နိုင်ပါတယ်။

![Diagram showing a client accessing a storage account after first obtaining an access token from an API.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/valet-key-example.png)

### Related Resources
*   [Gatekeeper pattern](gatekeeper-pattern.md)
*   [Static Content Hosting pattern](static-content-hosting-pattern.md)

အချုပ်ပြောရရင် Valet Key Pattern ဆိုတာ cloud application တွေမှာ ဖိုင်တွေနဲ့ data တွေကို အထိရောက်ဆုံး၊ အမြန်ဆုံးနဲ့ အလုံခြုံဆုံး နည်းလမ်းနဲ့ ကိုင်တွယ်ဖြေရှင်းပေးနိုင်တဲ့ မရှိမဖြစ် နည်းဗျူဟာတစ်ခု ဖြစ်ပါတယ်။
