# Quarantine Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ ပြင်ပကနေ ရရှိလာတဲ့ software တွေ၊ container images တွေနဲ့ packages တွေကို စိတ်ချရတယ်လို့ အတည်မပြုမချင်း system ထဲကို ပေးမဝင်ဘဲ ခေတ္တခဏ သီးခြားခွဲထားတဲ့ **Quarantine Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ဥပမာပေးရရင် "နိုင်ငံခြားက ပြန်လာတဲ့သူတွေကို ရောဂါပါမပါ စစ်ဆေးဖို့အတွက် Quarantine Center မှာ ခဏထားပြီး စစ်ဆေးသလိုမျိုး၊ software တွေကိုလည်း system ထဲကို တန်းမသုံးသေးဘဲ အရင်စစ်ဆေးတာ" မျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

ခေတ်မီ cloud application တွေက ကိုယ်တိုင်ရေးတဲ့ code တွေတင်မကဘဲ ပြင်ပ (Third-party) ကနေ ရယူတဲ့ အရာတွေအပေါ်မှာ အများကြီး အမှီပြုနေရပါတယ် -
*   **Open-source Libraries:** NuGet, NPM, Python packages တွေ။
*   **Public Container Images:** DockerHub က image တွေ။
*   **OS Images:** Vendor တွေဆီက ရတဲ့ virtual machine images တွေ။

ဒီလို ပြင်ပကလာတဲ့ အရာတွေအားလုံးကို ကျွန်တော်တို့က "မယုံကြည်ရသေးသူ (Untrusted)" အဖြစ် သတ်မှတ်ရပါမယ်။ ဘာဖြစ်လို့လဲဆိုတော့ သူတို့ထဲမှာ security vulnerabilities တွေ၊ malware တွေ သို့မဟုတ် ကိုယ့် system နဲ့ မကိုက်ညီတာတွေ ပါလာနိုင်လို့ပါ။ ဒါတွေကို တိုက်ရိုက် သုံးမိရင် system တစ်ခုလုံးရဲ့ လုံခြုံရေးနဲ့ တည်ငြိမ်မှုကို ထိခိုက်စေနိုင်ပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် software တစ်ခုကို system ထဲ မသွင်းခင်မှာ သေချာစစ်ဆေးတဲ့ လုပ်ငန်းစဉ် (Quarantine process) တစ်ခု ထားရှိရပါမယ်။

![This diagram shows the general Quarantine pattern workflow.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/quarantine.png)

အလုပ်လုပ်ပုံ အဆင့်ဆင့်ကတော့ -
1.  **Ingestion:** ပြင်ပက artifact ကို ရယူလိုက်တဲ့အခါ သူ့ကို တန်းမသုံးနိုင်အောင် ပိတ် (Block) ထားလိုက်ပါတယ်။
2.  **Verification:** သူ့ကို သီးခြား segmented environment တစ်ခုထဲမှာ ထည့်ပြီး စစ်ဆေးမှုတွေ လုပ်ပါတယ်။ (ဥပမာ - Vulnerability scanning, Malware detection, SBOM evaluation)။
3.  **Trust Marking:** စစ်ဆေးချက်တွေ အားလုံး အောင်မြင်ပြီး စိတ်ချရပြီဆိုမှ သူ့ကို "Trusted" လို့ သတ်မှတ်ပေးပါတယ်။
4.  **Publishing:** Trusted ဖြစ်သွားတဲ့ artifact ကိုမှ ကိုယ့်ရဲ့ ကိုယ်ပိုင် safe store (ဥပမာ - Private registry) ထဲကို ပြောင်းရွှေ့ပြီး system ထဲမှာ သုံးခွင့်ပေးလိုက်ပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Automation:** ဒီလုပ်ငန်းစဉ်က လူကိုယ်တိုင်လုပ်နေရင် အရမ်းကြာနိုင်ပါတယ်။ ဒါကြောင့် automation စနစ် (CI/CD pipeline နဲ့ တွဲပြီး) လုပ်ထားဖို့ လိုပါတယ်။
*   **Segmentation:** စစ်ဆေးနေတဲ့ အချိန်မှာ untrusted artifact က တခြား system တွေဆီကို မတော်တဆ မရောက်သွားအောင် network နဲ့ identity controls တွေနဲ့ သီးခြား ခွဲထားရပါမယ်။
*   **Continuous Scanning:** Quarantine ကနေ အောင်မြင်သွားရုံနဲ့ ထာဝရ စိတ်ချရပြီလို့ ပြောလို့ မရပါဘူး။ အသစ်အသစ်သော ခြိမ်းခြောက်မှုတွေ ရှိလာနိုင်တဲ့အတွက် continuous scanning စနစ်က အမြဲရှိနေရပါမယ်။
*   **Outsourcing:** ကိုယ်တိုင် quarantine process မဆောက်ချင်ရင် ဒီအလုပ်ကို အထူးပြုလုပ်ပေးတဲ့ ပြင်ပဝန်ဆောင်မှုတွေကိုလည်း သုံးနိုင်ပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   DockerHub, GitHub လိုမျိုး public registry တွေကနေ images တွေ ယူသုံးတဲ့အခါ။
*   NuGet, Maven လိုမျိုး public repositories ကနေ libraries တွေ ယူသုံးတဲ့အခါ။
*   Security က အရမ်းအရေးကြီးတဲ့ (ဥပမာ - ဘဏ်လုပ်ငန်း သို့မဟုတ် အစိုးရ လုပ်ငန်း) system တွေ တည်ဆောက်တဲ့အခါ။

### Workload Design

Quarantine pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Security](https://learn.microsoft.com/en-us/azure/well-architected/security/checklist) | ပြင်ပကလာတဲ့ အန္တရာယ်တွေကို system ထဲ မရောက်ခင်မှာ ကြိုတင်ကာကွယ်ပေးတဲ့အတွက် security ရဲ့ ပထမဆုံး ခံစစ်တံတိုင်း ဖြစ်ပါတယ်။ |
| [Operational Excellence](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/checklist) | စံချိန်စံညွှန်းမီတဲ့ စစ်ဆေးမှုတွေ လုပ်ဆောင်တဲ့အတွက် system ရဲ့ အရည်အသွေးကို မြှင့်တင်ပေးပါတယ်။ |

### Example (Azure Container Registry)

Azure မှာဆိုရင် OCI artifacts (Container images) တွေကို quarantine လုပ်ဖို့ Azure Container Registry (ACR) ကို သုံးနိုင်ပါတယ်။ Azure Functions နဲ့ Microsoft Defender for Containers ကို တွဲဖက်ပြီး images တွေကို auto-scan လုပ်ကာ စိတ်ချရမှ Trusted Registry ထဲကို push လုပ်တဲ့ စနစ်မျိုး တည်ဆောက်နိုင်ပါတယ်။

![This diagram shows Azure Container Registry implementation of the Quarantine pattern.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/quarantine-example.svg)

### Related Resources
*   [Secure development lifecycle (SDL)](https://learn.microsoft.com/en-us/azure/well-architected/security/secure-development-lifecycle)
*   [NuGet security best practices](https://learn.microsoft.com/en-us/nuget/concepts/security-best-practices)

အချုပ်ပြောရရင် Quarantine Pattern ဆိုတာ ကိုယ့်ရဲ့ software supply chain တစ်ခုလုံးကို ပြင်ပက အန္တရာယ်တွေ မကျရောက်အောင် စနစ်တကျ ကာကွယ်ပေးတဲ့ အလွန်အရေးကြီးတဲ့ လုံခြုံရေး ဗျူဟာတစ်ခု ဖြစ်ပါတယ်။
