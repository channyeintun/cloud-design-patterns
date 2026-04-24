# Asynchronous Request-Reply Pattern

မင်္ဂလာပါ! အခုပြောပြမှာကတော့ backend မှာ အလုပ်လုပ်နေတုန်း frontend က စောင့်နေစရာမလိုဘဲ အလုပ်တွေကို စနစ်တကျ ကိုင်တွယ်နိုင်တဲ့ **Asynchronous Request-Reply Pattern** အကြောင်းပဲ ဖြစ်ပါတယ်။ ဒါကို ရိုးရိုးရှင်းရှင်း ပြောရရင်တော့ "အလုပ်တစ်ခုကို ခိုင်းလိုက်တယ်၊ ပြီးရင် အဲဒီအလုပ်ရဲ့ အခြေအနေကို လှမ်းလှမ်းမေးပြီး အလုပ်ပြီးမှ ရလဒ်ကို သွားယူတဲ့" ပုံစံမျိုးပါ။

### Context and Problem (ဘာပြဿနာတွေ ကြောင့် သုံးကြတာလဲ?)

ခေတ်မီ application တွေမှာ frontend (ဥပမာ - Browser သို့မဟုတ် Mobile App) ကနေ API တွေကို လှမ်းခေါ်တဲ့အခါ အများအားဖြင့်တော့ 100 ms လောက်ပဲ ကြာတတ်ပါတယ်။ ဒါပေမဲ့ တချို့ အလုပ်တွေက အရမ်းကြာတတ်ပါတယ်။ ဥပမာ - Report တစ်ခု ထုတ်တာမျိုး၊ ပုံတွေကို size ပြောင်းတာမျိုး သို့မဟုတ် data အများကြီးကို process လုပ်ရတာမျိုးတွေပေါ့။

ဒီလို အလုပ်မျိုးတွေကို ပုံမှန်အတိုင်း (Synchronous) လှမ်းခေါ်ရင်:
*   Frontend က ရလဒ်မရမချင်း စောင့်နေရပြီး "Application က ကြောင်နေတယ် (Not Responding)" လို့ user က ထင်သွားနိုင်ပါတယ်။
*   Network connection က ကြာလာရင် ပြတ်သွားနိုင်ပါတယ်။
*   Backend ဘက်မှာလည်း request တွေ အများကြီး စုပုံလာပြီး system တစ်ခုလုံး နှေးသွားနိုင်ပါတယ်။

### Solution (ဘယ်လို ဖြေရှင်းမလဲ?)

ဒီပြဿနာကို ဖြေရှင်းဖို့အတွက် **HTTP Polling** နည်းလမ်းကို သုံးပါတယ်။ အလုပ်လုပ်ပုံ အဆင့်ဆင့်ကတော့ အခုလိုပါ -

1.  Client က အလုပ်တစ်ခု လုပ်ဖို့ API ကို လှမ်းခေါ်တယ်။
2.  API က အလုပ်ကို ချက်ချင်း လက်ခံလိုက်ပြီး "လက်ခံရရှိပါပြီ" ဆိုတဲ့ အဓိပ္ပာယ်ရတဲ့ **HTTP 202 (Accepted)** status ကို ပြန်ပေးတယ်။
3.  အဲဒီပြန်ပေးတဲ့ response ထဲမှာ အလုပ်ရဲ့ အခြေအနေ (Status) ကို ဘယ်မှာ လှမ်းစစ်လို့ရလဲဆိုတဲ့ URL (Location) တစ်ခု ပါလာပါလိမ့်မယ်။
4.  Client က အဲဒီ URL ကို ခဏခဏ လှမ်းခေါ် (Polling လုပ်) ပြီး အလုပ်ပြီးပြီလားလို့ စစ်တယ်။ အလုပ်မပြီးသေးရင် "In Progress" လို့ ပြနေမယ်။
5.  အလုပ်ပြီးသွားပြီဆိုရင်တော့ status endpoint ကနေ ရလဒ်ရှိတဲ့ URL ဆီကို လမ်းညွှန် (Redirect) ပေးလိုက်ပါမယ်။

![Diagram that shows the request and response flow for asynchronous HTTP requests.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/async-request.png)

### Issues and Considerations (သတိထားရမယ့် အချက်များ)

*   **Status Endpoint:** အလုပ်ရဲ့ status ကို စစ်ဖို့ သီးခြား endpoint တစ်ခု ထားတာက ပိုကောင်းပါတယ်။ မဟုတ်ရင် data အစစ်နဲ့ status စစ်တာ ရောထွေးသွားနိုင်ပါတယ်။
*   **Retry-After Header:** HTTP 202 ပြန်တဲ့အခါ `Retry-After` header ထည့်ပေးသင့်ပါတယ်။ ဒါမှ client က ဘယ်နှစ်စက္ကန့်နေရင် ပြန်စစ်ရမလဲဆိုတာ သိမှာပါ။
*   **Idempotency:** Client က connection ပြတ်သွားလို့ request ကို ထပ်ပို့မိရင် အလုပ်တွေ နှစ်ခါ ဖြစ်မသွားအောင် `Idempotency-Key` သုံးပြီး ကာကွယ်သင့်ပါတယ်။
*   **Cancellation:** အလုပ်က အရမ်းကြာနေလို့ user က ပယ်ဖျက် (Cancel) ချင်ရင် DELETE operation တစ်ခု ထားပေးဖို့ လိုအပ်ပါတယ်။

### ဘယ်အချိန်မှာ သုံးသင့်သလဲ?

*   Browser applications တွေလိုမျိုး callback endpoint ပေးဖို့ ခက်ခဲတဲ့ နေရာတွေမှာ။
*   Firewall ကန့်သတ်ချက်တွေကြောင့် backend ကနေ client ဆီ ပြန်ခေါ်ဖို့ (Callback) မဖြစ်နိုင်တဲ့အခါ။
*   WebSockets ဒါမှမဟုတ် Webhooks လို ခေတ်မီတဲ့ နည်းလမ်းတွေကို အသုံးမပြုနိုင်တဲ့ system တွေနဲ့ ချိတ်ဆက်တဲ့အခါ။

### ဘယ်အချိန်မှာ မသုံးသင့်ဘူးလဲ?

*   Real-time data တွေ လိုချင်တဲ့အခါ (ဥပမာ - Chat application)။ ဒါမျိုးဆိုရင် Server-Sent Events (SSE) သို့မဟုတ် WebSockets ကို သုံးတာ ပိုကောင်းပါတယ်။
*   Azure Event Grid လိုမျိုး asynchronous notification ပေးနိုင်တဲ့ service တွေ သုံးလို့ရနေတဲ့အခါ။

### Workload Design

Asynchronous Request-Reply pattern ကို သုံးတဲ့အခါ [Azure Well-Architected Framework pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars) တွေနဲ့ ဘယ်လို ကိုက်ညီမှု ရှိသလဲဆိုတာ အောက်က table မှာ ကြည့်နိုင်ပါတယ် -

| Pillar | How this pattern supports pillar goals |
| --- | --- |
| [Performance Efficiency](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) | ဒီ pattern က backend မှာ အလုပ်တွေ အရမ်းကြာနေရင်တောင် frontend က request တွေကို ချက်ချင်း လက်ခံနိုင်အောင် လုပ်ပေးတဲ့အတွက် system ရဲ့ responsiveness ကို ကောင်းမွန်စေပါတယ်။ |

### Example

အောက်က code ကတော့ Azure Functions သုံးပြီး ဒီ pattern ကို ဘယ်လို implement လုပ်မလဲဆိုတာ ပြထားတာပါ။

![Diagram of the structure of the Asynchronous Request Reply pattern in Functions.](https://learn.microsoft.com/en-us/azure/architecture/patterns/_images/async-request-fn.png)

**1. အလုပ်ကို လက်ခံတဲ့အပိုင်း (AsyncProcessingWorkAcceptor)**
ဒီ function က အလုပ်ကို လက်ခံပြီး queue ထဲ ထည့်ပေးပါတယ်၊ ပြီးရင် client ကို status စစ်လို့ရမယ့် URL ပြန်ပေးပါတယ်။

```csharp
public class AsyncProcessingWorkAcceptor(ServiceBusClient _serviceBusClient)
{
    [Function("AsyncProcessingWorkAcceptor")]
    public async Task<IActionResult> Run(
        [HttpTrigger(AuthorizationLevel.Anonymous, "post", Route = null)] HttpRequest req,
        [FromBody] CustomerPOCO customer)
    {
        string requestId = Guid.NewGuid().ToString();
        string statusUrl = $"https://{Environment.GetEnvironmentVariable("WEBSITE_HOSTNAME")}/api/RequestStatus/{requestId}";

        // Queue ထဲကို message ထည့်တဲ့အပိုင်း
        var messagePayload = JsonConvert.SerializeObject(customer);
        var message = new ServiceBusMessage(messagePayload);
        message.ApplicationProperties.Add("RequestGUID", requestId);
        var sender = _serviceBusClient.CreateSender("outqueue");
        await sender.SendMessageAsync(message);

        // ၅ စက္ကန့်နေရင် ပြန်စစ်ဖို့ ပြောတာ
        req.HttpContext.Response.Headers["Retry-After"] = "5";
        return new AcceptedResult(statusUrl, null);
    }
}
```

**2. အခြေအနေကို စစ်ဆေးတဲ့အပိုင်း (AsyncOperationStatusChecker)**
ဒီ function ကတော့ အလုပ်ပြီးပြီလားဆိုတာကို client က လာစစ်တဲ့အခါ ဖြေကြားပေးတဲ့ အပိုင်းပါ။

```csharp
public class AsyncOperationStatusChecker(ILogger<AsyncOperationStatusChecker> _logger)
{
    [Function("AsyncOperationStatusChecker")]
    public async Task<IActionResult> Run(
        [HttpTrigger(AuthorizationLevel.Anonymous, "get", Route = "RequestStatus/{requestId}")] HttpRequest req,
        [BlobInput("data/{requestId}.blobdata", Connection = "DataStorage")] BlockBlobClient inputBlob, string requestId)
    {
        if (await inputBlob.ExistsAsync())
        {
            // အလုပ်ပြီးသွားရင် ရလဒ်ဆီ redirect လုပ်တာ
            return new StatusCodeResult(StatusCodes.Status303SeeOther);
        }
        else
        {
            // အလုပ်မပြီးသေးရင် 200 OK နဲ့ "In progress" လို့ ပြတာ
            return new OkObjectResult(new { status = "In progress" });
        }
    }
}
```

### Next Steps
*   [Web API design](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design)
*   [Retry pattern](retry-pattern.md)

### Related Resources
*   [Queue-Based Load Leveling pattern](queue-based-load-leveling-pattern.md)
*   [Choreography pattern](choreography-pattern.md)
*   [Saga pattern](saga-pattern.md)

အချုပ်ပြောရရင် Asynchronous Request-Reply Pattern က အချိန်ကြာတဲ့ အလုပ်တွေကို system မနှေးသွားစေဘဲ စနစ်တကျနဲ့ user experience ကောင်းကောင်း ကိုင်တွယ်နိုင်ဖို့ ကူညီပေးတဲ့ pattern တစ်ခု ဖြစ်ပါတယ်။
