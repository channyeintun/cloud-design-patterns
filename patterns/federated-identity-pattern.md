# Federated Identity Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ application မှာ ကိုယ်တိုင် login စနစ်တွေ လိုက်ဆောက်မနေဘဲ ပြင်ပက ယုံကြည်စိတ်ချရတဲ့ identity provider တွေ (ဥပမာ - Google, Facebook, Microsoft) ဆီကို လွှဲပေးလိုက်တဲ့ **Federated Identity Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ပြောရရင်တော့ "အိမ်တိုင်းအတွက် သီးခြားသော့တွေ မလုပ်တော့ဘဲ၊ လူတိုင်းသုံးနေကျ master key (သို့မဟုတ်) တရားဝင် မှတ်ပုံတင်နဲ့ပဲ အဝင်အထွက် လုပ်ခွင့်ပေးလိုက်တာ" မျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

ကျွန်တော်တို့ website သို့မဟုတ် application တွေ အများကြီး သုံးတဲ့အခါ application တိုင်းအတွက် password တွေ အသစ်လိုက်မှတ်နေရရင်:
*   **Disjointed UX:** User တွေက password တွေ မေ့သွားတတ်ပြီး အသုံးပြုရတာ အဆင်မပြေ ဖြစ်လာပါတယ်။
*   **Security Vulnerabilities:** User တစ်ယောက် အလုပ်ထွက်သွားရင် သို့မဟုတ် account ပိတ်ချင်ရင် application တိုင်းမှာ လိုက်ပိတ်နေရတာက ခက်ခဲပြီး ကျန်နေခဲ့ရင် လုံခြုံရေးအရ စိုးရိမ်ရပါတယ်။
*   **User Management Overhead:** Admin တွေက password reset လုပ်ပေးရတာနဲ့ user database တွေကို စီမံရတာ လက်ဝင်လှပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့ user authentication ကို application code ထဲကနေ ခွဲထုတ်လိုက်ပြီး ယုံကြည်စိတ်ချရတဲ့ **Identity Provider (IdP)** ဆီကို လွှဲပေးလိုက်တာပါ။

![An overview of federated authentication](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/federated-identity-overview.png)

အလုပ်လုပ်ပုံမှာ အဓိက အဆင့်တွေကတော့ -
1.  **Trust Relationship:** Application က IdP (ဥပမာ - Google) ကို ယုံကြည်ကြောင်း သတ်မှတ်ထားရပါမယ်။
2.  **Authentication:** User က login ဝင်ချင်တဲ့အခါ application ကနေ IdP ရဲ့ login page ဆီ လမ်းကြောင်းလွှဲပေးပါတယ်။
3.  **Security Token:** User က IdP မှာ login အောင်မြင်သွားရင် IdP ကနေ application ဆီကို "ဒီ user က ဘယ်သူပါ" ဆိုတဲ့ အချက်အလက်တွေပါတဲ့ **Security Token** (Claim-based token) တစ်ခု ပြန်ပို့ပေးပါတယ်။
4.  **Authorization:** Application က အဲဒီ token ကို စစ်ဆေးပြီး user ကို ဝင်ခွင့်ပေးလိုက်ပါတယ်။

### Advantages (အားသာချက်များ)

*   **Single Sign-On (SSO):** User က တစ်ခါပဲ login ဝင်ရုံနဲ့ application ပေါင်းစုံကို သုံးနိုင်သွားပါတယ်။
*   **Reduced Management:** Application မှာ user တွေရဲ့ password တွေကို သိမ်းထားစရာ မလိုတော့ဘဲ identity management အလုပ်တွေကို IdP ကပဲ တာဝန်ယူပေးသွားမှာ ဖြစ်ပါတယ်။
*   **Improved Security:** IdP တွေမှာပါတဲ့ Multi-factor authentication (MFA) လိုမျိုး အဆင့်မြင့် လုံခြုံရေးတွေကို အလွယ်တကူ သုံးနိုင်သွားပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Single Point of Failure:** IdP သာ ဒေါင်းသွားရင် application ကိုလည်း login ဝင်လို့ ရမှာ မဟုတ်တော့ပါဘူး။ ဒါကြောင့် ယုံကြည်စိတ်ချရတဲ့ IdP ကို ရွေးချယ်ဖို့ လိုအပ်ပါတယ်။
*   **Home Realm Discovery (HRD):** အကယ်၍ IdP ပေါင်းစုံ (ဥပမာ - Google ရော Facebook ရော) လက်ခံထားရင် user ကို ဘယ် IdP ဆီ ပို့ပေးရမလဲဆိုတာကို system က သိအောင် လုပ်ထားရပါမယ်။
*   **Data Matching:** IdP ကနေ ရလာတဲ့ user ID နဲ့ ကိုယ့် application ထဲမှာ ရှိပြီးသား user data တွေနဲ့ ဘယ်လို ချိတ်ဆက်မလဲဆိုတာ စဉ်းစားထားရပါမယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   လုပ်ငန်းခွင် (Enterprise) ထဲမှာ ဝန်ထမ်းတွေကို application ပေါင်းစုံအတွက် password တစ်ခုတည်းနဲ့ သုံးစေချင်တဲ့အခါ (SSO)။
*   B2B applications တွေမှာ မိတ်ဖက်ကုမ္ပဏီက လူတွေကို သူတို့ရဲ့ ကိုယ်ပိုင် account တွေနဲ့ပဲ ကိုယ့် system ထဲ ပေးဝင်ချင်တဲ့အခါ။
*   SaaS applications တွေမှာ customer ပေါင်းစုံက သူတို့ စိတ်ကြိုက် IdP (ဥပမာ - LinkedIn, Google) နဲ့ login ဝင်စေချင်တဲ့အခါ။

### Workload Design

Federated Identity pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Reliability](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) | Authentication အပိုင်းကို SLO မြင့်မားတဲ့ external IdP တွေဆီ လွှဲပေးထားတဲ့အတွက် ကိုယ့် application မှာ authentication ပိုင်းအတွက် စိတ်ပူစရာ မလိုတော့ပါဘူး။ |
| [Security](https://learn.microsoft.com/en-us/azure/well-architected/security/checklist) | IdP တွေရဲ့ အဆင့်မြင့် threat detection နဲ့ modern protocols တွေကို အသုံးပြုနိုင်တဲ့အတွက် လုံခြုံရေး ပိုမို ခိုင်မာစေပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | User management အလုပ်တွေကို offload လုပ်လိုက်တဲ့အတွက် application ရဲ့ resources တွေကို အဓိက အလုပ်တွေမှာပဲ အာရုံစိုက် သုံးနိုင်ပါတယ်။ |

### Example (SaaS Application with AD FS)

ဥပမာ - SaaS application တစ်ခုမှာ company ပေါင်းစုံက ဝန်ထမ်းတွေ သုံးနေကြတယ် ဆိုပါစို့။ ဝန်ထမ်းတွေက သူတို့ company ရဲ့ Active Directory (AD FS) နဲ့ authentication လုပ်မယ်၊ ပြီးရင် ရလာတဲ့ token ကို SaaS application ဆီ ပို့ပေးမယ်။ SaaS application က အဲဒီ token ကို ယုံကြည်ပြီး ဝန်ထမ်းကို ဝင်ခွင့်ပေးလိုက်တဲ့ ပုံစံမျိုး ဖြစ်ပါတယ်။

![How users at a large enterprise subscriber access the application](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/federated-identity-multitenant.png)

### Related Resources
*   [Gatekeeper pattern](gatekeeper-pattern.md)
*   [Gateway Offloading pattern](gateway-offloading-pattern.md)

အချုပ်ပြောရရင် Federated Identity Pattern ဆိုတာ authentication အလုပ်တွေကို ကျွမ်းကျင်တဲ့သူတွေ (IdP) ဆီ လွှဲပေးလိုက်ခြင်းအားဖြင့် user experience ကို ပိုကောင်းစေသလို၊ လုံခြုံရေးနဲ့ စီမံခန့်ခွဲမှုကိုလည်း ပိုမို လွယ်ကူစေတဲ့ နည်းလမ်းကောင်းတစ်ခု ဖြစ်ပါတယ်။
