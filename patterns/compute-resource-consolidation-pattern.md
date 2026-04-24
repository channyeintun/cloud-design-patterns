# Compute Resource Consolidation Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ cloud ပေါ်မှာ အလုပ်မျိုးစုံလုပ်တဲ့အခါ ကုန်ကျစရိတ် သက်သာစေဖို့နဲ့ resource တွေကို အကျိုးရှိရှိ အသုံးချနိုင်ဖို့အတွက် အလုပ်အသေးလေးတွေကို တစ်နေရာတည်းမှာ စုစည်းပြီး လုပ်ဆောင်တဲ့ **Compute Resource Consolidation Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို အရိုးရှင်းဆုံး ပြောရရင်တော့ "အလုပ်တစ်ခုချင်းစီအတွက် server တစ်လုံးစီ သီးသန့်မဝယ်ဘဲ၊ server တစ်လုံးတည်းမှာ အလုပ်တွေ အများကြီး စုလုပ်တာ" မျိုးပါပဲ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

Cloud applications တွေမှာ အလုပ်အမျိုးမျိုး (ဥပမာ - Web UI ပြတာ၊ queue ထဲက message ဖတ်တာ၊ background job လုပ်တာ) ရှိနိုင်ပါတယ်။ ဒါတွေကို အစပိုင်းမှာ တစ်ခုချင်းစီအတွက် သီးခြား server (ဥပမာ - VM သို့မဟုတ် App Service) တွေနဲ့ run လေ့ရှိပါတယ်။ ဒါက design ဆွဲရတာ ရိုးရှင်းပေမဲ့ ပြဿနာက:
*   **Cost:** အလုပ်တစ်ခုချင်းစီအတွက် သီးခြား server တွေ ဝယ်ထားရလို့ ကုန်ကျစရိတ် ပိုများပါတယ်။
*   **Idle Resources:** တချို့ အလုပ်တွေက ခဏပဲလုပ်တာ သို့မဟုတ် အမြဲမလုပ်တာမျိုး ဖြစ်နိုင်ပါတယ်။ အဲဒီအခါမှာ server က ဘာမှမလုပ်ဘဲ အလကား ဖြစ်နေပေမဲ့ ပိုက်ဆံကတော့ ပေးနေရပါတယ်။
*   **Management Complexity:** Server တွေ အရမ်းများလာရင် ဒါတွေကို စောင့်ကြည့်ဖို့နဲ့ update လုပ်ဖို့ (Maintenance) ခက်ခဲလာပါတယ်။

![Diagram that shows tasks that use a set of dedicated computational units in a cloud environment.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/compute-resource-consolidation-diagram.png)

အပေါ်က ပုံမှာ မြင်ရတဲ့အတိုင်း အလုပ်တစ်ခုချင်းစီအတွက် သီးခြား server တွေ ထားတာက resource utilization နည်းပြီး စရိတ်ကြီးစေပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် အလုပ်တွေကို သင့်တော်သလို စုစည်းပြီး server တစ်လုံးတည်း (သို့မဟုတ် computational unit တစ်ခုတည်း) မှာ run လိုက်တာပါ။

ဒီလိုလုပ်တဲ့အခါ အောက်ပါအချက်တွေအပေါ် မူတည်ပြီး စုစည်းသင့်ပါတယ် -
*   **Scalability:** အတူတူ scale လုပ်လို့ရမယ့် အလုပ်တွေကို စုသင့်ပါတယ်။ ဥပမာ - traffic တက်လာရင် အတူတူ server တိုးဖို့လိုမယ့် အလုပ်မျိုးတွေပေါ့။
*   **Resource Requirements:** CPU အများကြီးသုံးတဲ့ အလုပ်နဲ့ Memory အများကြီးသုံးတဲ့ အလုပ်ကို တွဲထားတာက ပိုကောင်းပါတယ်။ CPU ကြီးပဲ သုံးတဲ့ အလုပ်နှစ်ခုကို တွဲထားရင်တော့ တစ်ခုနဲ့တစ်ခု လုနေပြီး system နှေးသွားနိုင်ပါတယ်။
*   **Elasticity:** Cloud ရဲ့ elastic feature ကို သုံးပြီး အလုပ်တွေ များလာရင် server instance တွေ တိုးလိုက်၊ လျော့သွားရင် ပြန်လျှော့လိုက် လုပ်ခြင်းအားဖြင့် ကုန်ကျစရိတ်ကို အထိရောက်ဆုံး လျှော့ချနိုင်ပါတယ်။

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Contention (လုယက်မှု):** အလုပ်တွေက CPU သို့မဟုတ် Memory အတွက် တစ်ခုနဲ့တစ်ခု လုနေတာမျိုး မဖြစ်အောင် သတိထားရပါမယ်။
*   **Fault Tolerance:** Server တစ်လုံးတည်းမှာ အလုပ်တွေ စုထားတဲ့အတွက် အဲဒီ server သာ ပျက်သွားရင် အလုပ်တွေ အကုန်လုံး ရပ်တန့်သွားနိုင်ပါတယ်။ ဒါကြောင့် reliability ပိုအရေးကြီးတဲ့ အလုပ်တွေကိုတော့ သီးခြား ခွဲထားသင့်ပါတယ်။
*   **Security:** အလုပ်တွေ အများကြီးကို server တစ်ခုတည်းမှာ ထားတဲ့အခါ တစ်ခုက security breach ဖြစ်ရင် ကျန်တဲ့ အလုပ်တွေပါ ထိခိုက်နိုင်ပါတယ်။ အလုပ်တွေကြားမှာ trust level ဘယ်လောက်ရှိလဲဆိုတာ စဉ်းစားရပါမယ်။
*   **Release Cadence:** အလုပ်တစ်ခုကို update လုပ်ချင်တိုင်း ကျန်တဲ့ အလုပ်တွေပါ ပြိုင်တူ redeploy လုပ်ရတာမျိုး ဖြစ်နိုင်လို့ development team တွေရဲ့ အလုပ်လုပ်ပုံကိုလည်း ထည့်သွင်းစဉ်းစားရပါမယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   အလုပ်တစ်ခုချင်းစီအတွက် သီးခြား server ထားရတာ ကုန်ကျစရိတ် မကာမိတဲ့အခါ။
*   အလုပ်တွေက မကြာခဏဆိုသလို idle (ဘာမှမလုပ်ဘဲ) ဖြစ်နေတတ်တဲ့အခါ။
*   စရိတ်သက်သာဖို့က ပိုပြီး အရေးကြီးတဲ့အခါ။

### ဘယ်အချိန်မှာ မသုံးသင့်ဘူးလဲ?

*   အလုပ်တွေက အရမ်းကို critical ဖြစ်ပြီး တစ်ခုခုမှားရင် system တစ်ခုလုံး ဒေါင်းမသွားစေချင်တဲ့အခါ။
*   အရမ်းကို sensitive ဖြစ်တဲ့ data တွေကို ကိုင်တွယ်ရလို့ သီးခြား လုံခြုံရေး ပတ်ဝန်းကျင် လိုအပ်တဲ့အခါ။

### Workload Design

Compute Resource Consolidation pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Cost Optimization](https://learn.microsoft.com/en-us/azure/well-architected/cost-optimization/checklist) | Resource တွေကို စုစည်းအသုံးပြုခြင်းအားဖြင့် အသုံးမပြုဘဲ ကျန်နေတဲ့ provisioned capacity တွေကို လျှော့ချပေးနိုင်ပြီး ကုန်ကျစရိတ်ကို အထိရောက်ဆုံး ဖြစ်စေပါတယ်။ |
| [Operational Excellence](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/checklist) | Server တွေ အရေအတွက် လျော့နည်းသွားတဲ့အတွက် စီမံခန့်ခွဲရတာ ပိုပြီး homogéneo ဖြစ်လာပြီး monitoring နဲ့ automation လုပ်ငန်းစဉ်တွေကို ပိုမို ရိုးရှင်းစေပါတယ်။ |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | Spare capacity တွေကို အကျိုးရှိရှိ သုံးနိုင်တဲ့အတွက် overprovisioning ကို လျှော့ချပေးနိုင်ပါတယ်။ |

### Example

Azure မှာဆိုရင် အခုလို နည်းလမ်းတွေနဲ့ implement လုပ်နိုင်ပါတယ် -
*   **App Service Plan:** App Service plan တစ်ခုတည်းမှာ Web Apps အများကြီးကို စုပြီး run လို့ ရပါတယ်။
*   **AKS (Kubernetes):** Node (server) တစ်လုံးတည်းမှာ container ပေါင်းစုံကို စုပြီး run လို့ ရပါတယ်။
*   **Azure Functions (Consumption Plan):** ဒါကတော့ serverless ပုံစံဖြစ်ပြီး ကိုယ်သုံးသလောက်ပဲ ပေးရတာဖြစ်လို့ resource consolidation ကို backend မှာ အလိုအလျောက် လုပ်ပေးသွားတာ ဖြစ်ပါတယ်။

### Related Resources
*   [Sharding pattern](sharding-pattern.md)
*   [Sidecar pattern](sidecar-pattern.md)

အချုပ်ပြောရရင် Compute Resource Consolidation Pattern ဆိုတာ "အရင်းအနှီးကို အကျိုးအရှိဆုံး ဖြစ်အောင် လိုအပ်တဲ့ အလုပ်တွေကို သင့်တော်သလို စုစည်းပြီး လုပ်ဆောင်တဲ့" ကုန်ကျစရိတ် ချွေတာရေး နည်းလမ်းကောင်းတစ်ခု ဖြစ်ပါတယ်။
