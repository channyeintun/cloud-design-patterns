# Static Content Hosting Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ website တစ်ခုရဲ့ မပြောင်းလဲတဲ့ အစိတ်အပိုင်းတွေ (ဥပမာ - ပုံတွေ၊ CSS, JS ဖိုင်တွေ) ကို server ပေါ်မှာ တင်မထားဘဲ စျေးသက်သာတဲ့ cloud storage ပေါ်မှာ တင်ပြီး တိုက်ရိုက် ထုတ်လွှင့်တဲ့ **Static Content Hosting Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ဥပမာပေးရရင် "ဟိုတယ်တစ်ခုမှာ အစားအသောက်တွေကို စားဖိုမှူးက ချက်ပြုတ်ပေးရပေမဲ့ (Dynamic content)၊ ရေသန့်ဘူးတွေနဲ့ မုန့်ထုပ်တွေကိုတော့ စားဖိုမှူးကို အလုပ်မရှုပ်စေဘဲ အပြင်က စင်ပေါ်မှာပဲ တန်းယူလို့ရအောင် ထားထားသလိုမျိုး" ပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Web server တွေက ပုံမှန်အားဖြင့် code တွေကို run ပြီး dynamic အဖြေတွေ ထုတ်ပေးဖို့ (Rendering) အတွက် အကောင်းဆုံး ပြင်ဆင်ထားတာပါ။
*   **Wasted Resources:** Server က ချက်ပြုတ်ရမယ့် (Dynamic) အလုပ်တွေ လုပ်နေရတဲ့ကြားထဲမှာ ပုံတွေ၊ ဗီဒီယိုတွေ ပေးပို့ရတဲ့ အလုပ်ကိုပါ လုပ်နေရရင် သူ့ရဲ့ CPU နဲ့ memory တွေ အလဟဿ ဖြစ်ကုန်ပါတယ်။
*   **Scalability:** User တွေ အများကြီး ရုတ်တရက် ရောက်လာရင် server က ပုံတွေ ပို့ပေးနေရတာနဲ့တင် ဝန်ပိပြီး နှေးသွားနိုင်ပါတယ်။
*   **Cost:** Web server (Compute instances) တွေက cloud storage (ဥပမာ - Azure Blob Storage) ထက် စျေးအများကြီး ပိုကြီးပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် မပြောင်းလဲတဲ့ content တွေ (Static content) အားလုံးကို storage service ပေါ် တင်လိုက်တာပါ။

![Delivering static parts of an application directly from a storage service](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/static-content-hosting-pattern.png)

အလုပ်လုပ်ပုံကတော့ -
1.  **Offloading:** ပုံတွေ၊ style sheets တွေ၊ script တွေနဲ့ PDF documents တွေကို storage container ထဲမှာ သိမ်းထားပါတယ်။
2.  **Direct Delivery:** User ရဲ့ browser က အဲဒီ storage service ရဲ့ HTTP endpoint ဆီကနေ အဲဒီဖိုင်တွေကို တိုက်ရိုက် ဆွဲယူပါတယ်။ Server ဆီကို သွားစရာ မလိုတော့ပါဘူး။
3.  **Dynamic Logic Only:** Web server ကတော့ တကယ့် business logic (ဥပမာ - database query လုပ်တာ) ကိုပဲ အာရုံစိုက် လုပ်ဆောင်ပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **CDN Integration:** ပိုပြီး မြန်ချင်ရင် Content Delivery Network (CDN) နဲ့ တွဲသုံးသင့်ပါတယ်။ ဒါမှ ကမ္ဘာအနှံ့မှာ ရှိတဲ့ user တွေက သူတို့နဲ့ အနီးဆုံး နေရာကနေ data တွေကို မြန်မြန် ရမှာပါ။
*   **Versioning:** Static ဖိုင်တွေ (ဥပမာ - JS ဖိုင်) ကို update လုပ်တဲ့အခါ browser က cache သိမ်းထားတာမျိုး ရှိတတ်ပါတယ်။ ဒါကြောင့် ဖိုင်နာမည်မှာ version နံပါတ်လေးတွေ ထည့်ပေးဖို့ လိုပါတယ်။
*   **Security:** Storage container ကို public ဖတ်ရုံပဲ (Public read) ခွင့်ပြုရပါမယ်။ ဘယ်သူမှ လာရေးလို့ မရအောင် (Public write) ပိတ်ထားဖို့ အရမ်းအရေးကြီးပါတယ်။ အရေးကြီးတဲ့ ဖိုင်တွေအတွက်ဆိုရင် [Valet Key pattern](valet-key-pattern.md) နဲ့ တွဲသုံးရပါမယ်။
*   **Custom Domains:** Storage service တွေက ပုံမှန်အားဖြင့် URL အရှည်ကြီးတွေ ပေးတတ်ပါတယ်။ ကိုယ့်ရဲ့ domain နာမည်နဲ့ သုံးချင်ရင် configuration အနည်းငယ် လုပ်ဖို့ လိုပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Website တစ်ခုရဲ့ hosting စရိတ်ကို လျှော့ချချင်တဲ့အခါ။
*   Static content တွေ အရမ်းများတဲ့ (ဥပမာ - ပုံတွေ၊ document တွေ အများကြီးပါတဲ့) application တွေမှာ။
*   Static website သီးသန့် (ဥပမာ - Single Page Application) တွေ တည်ဆောက်တဲ့အခါ။

### Workload Design

Static Content Hosting pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Cost Optimization](https://learn.microsoft.com/en-us/azure/well-architected/cost-optimization/checklist) | စျေးကြီးတဲ့ server တွေအစား စျေးသက်သာတဲ့ storage ကို သုံးတဲ့အတွက် စရိတ်ကို သိသိသာသာ လျှော့ချပေးပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | Server ရဲ့ ဝန်ကို လျှော့ချပေးပြီး user ဆီကို data တွေ ပိုမြန်မြန် ရောက်အောင် ကူညီပေးပါတယ်။ |

### Real-world Example (Azure)

Azure မှာဆိုရင် [Azure Storage Static Website Hosting](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-static-website) ကို သုံးပြီး `$web` ဆိုတဲ့ container ထဲကို ဖိုင်တွေ ထည့်ရုံပါပဲ။ ပိုပြီး performance ကောင်းချင်ရင် **Azure CDN** သို့မဟုတ် **Azure Front Door** နဲ့ တွဲသုံးနိုင်ပါတယ်။

### Related Resources
*   [Valet Key pattern](valet-key-pattern.md)
*   [Content Delivery Network (CDN) guidance](https://learn.microsoft.com/en-us/azure/architecture/best-practices/cdn)

အချုပ်ပြောရရင် Static Content Hosting Pattern ဆိုတာ cloud application တွေမှာ စွမ်းဆောင်ရည်ကို မြှင့်တင်ပေးပြီး စရိတ်ကို အထိရောက်ဆုံး လျှော့ချပေးနိုင်တဲ့ အလွန်ရိုးရှင်းပြီး အစွမ်းထက်တဲ့ နည်းလမ်းတစ်ခု ဖြစ်ပါတယ်။
