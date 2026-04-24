# Azure Cloud Design Patterns (မြန်မာဘာသာ)

မင်္ဂလာပါ! Cloud Architecture လောကထဲကို စိတ်ဝင်စားလို့ ရောက်လာကြတဲ့ သူငယ်ချင်းများအားလုံးကို ကြိုဆိုပါတယ်။ 

ဒီ Repository လေးကတော့ Microsoft Azure ရဲ့ official **Cloud Design Patterns** ၄၄ ခုစလုံးကို နည်းပညာဆွေးနွေးပွဲ (Tech Seminar) တစ်ခုမှာ ပြောပြနေသလိုမျိုး လွယ်ကူရိုးရှင်းတဲ့ မြန်မာစကားပြေနဲ့ စုစည်းတင်ပြထားတဲ့ နေရာလေး ဖြစ်ပါတယ်။ 

Cloud ပေါ်မှာ application တွေ တည်ဆောက်တဲ့အခါ ကြုံတွေ့ရလေ့ရှိတဲ့ အခက်အခဲတွေကို ကမ္ဘာကျော် engineer ကြီးတွေက ဘယ်လို နည်းဗျူဟာတွေ သုံးပြီး ဖြေရှင်းခဲ့ကြသလဲဆိုတာကို ဒီမှာ လေ့လာနိုင်ပါတယ်။

---

## Patterns Index (မာတိကာ)

ဒီမှာတော့ pattern ၄၄ ခုစလုံးကို အက္ခရာစဉ်အလိုက် ကြည့်ရှုနိုင်ပါတယ် -

1.  [Ambassador Pattern](patterns/ambassador-pattern.md)
2.  [Anti-Corruption Layer Pattern](patterns/anti-corruption-layer-pattern.md)
3.  [Asynchronous Request-Reply Pattern](patterns/asynchronous-request-reply-pattern.md)
4.  [Backends for Frontends Pattern](patterns/backends-for-frontends-pattern.md)
5.  [Bulkhead Pattern](patterns/bulkhead-pattern.md)
6.  [Cache-Aside Pattern](patterns/cache-aside-pattern.md)
7.  [Choreography Pattern](patterns/choreography-pattern.md)
8.  [Circuit Breaker Pattern](patterns/circuit-breaker-pattern.md)
9.  [Claim Check Pattern](patterns/claim-check-pattern.md)
10. [Compensating Transaction Pattern](patterns/compensating-transaction-pattern.md)
11. [Competing Consumers Pattern](patterns/competing-consumers-pattern.md)
12. [Compute Resource Consolidation Pattern](patterns/compute-resource-consolidation-pattern.md)
13. [CQRS Pattern](patterns/cqrs-pattern.md)
14. [Deployment Stamps Pattern](patterns/deployment-stamps-pattern.md)
15. [Edge Workload Configuration Pattern](patterns/edge-workload-configuration-pattern.md)
16. [Event Sourcing Pattern](patterns/event-sourcing-pattern.md)
17. [External Configuration Store Pattern](patterns/external-configuration-store-pattern.md)
18. [Federated Identity Pattern](patterns/federated-identity-pattern.md)
19. [Gatekeeper Pattern](patterns/gatekeeper-pattern.md)
20. [Gateway Aggregation Pattern](patterns/gateway-aggregation-pattern.md)
21. [Gateway Offloading Pattern](patterns/gateway-offloading-pattern.md)
22. [Gateway Routing Pattern](patterns/gateway-routing-pattern.md)
23. [Geode Pattern](patterns/geode-pattern.md)
24. [Health Endpoint Monitoring Pattern](patterns/health-endpoint-monitoring-pattern.md)
25. [Index Table Pattern](patterns/index-table-pattern.md)
26. [Leader Election Pattern](patterns/leader-election-pattern.md)
27. [Materialized View Pattern](patterns/materialized-view-pattern.md)
28. [Messaging Bridge Pattern](patterns/messaging-bridge-pattern.md)
29. [Pipes and Filters Pattern](patterns/pipes-and-filters-pattern.md)
30. [Priority Queue Pattern](patterns/priority-queue-pattern.md)
31. [Publisher-Subscriber Pattern](patterns/publisher-subscriber-pattern.md)
32. [Quarantine Pattern](patterns/quarantine-pattern.md)
33. [Queue-Based Load Leveling Pattern](patterns/queue-based-load-leveling-pattern.md)
34. [Rate Limiting Pattern](patterns/rate-limiting-pattern.md)
35. [Retry Pattern](patterns/retry-pattern.md)
36. [Saga Pattern](patterns/saga-pattern.md)
37. [Scheduler Agent Supervisor Pattern](patterns/scheduler-agent-supervisor-pattern.md)
38. [Sequential Convoy Pattern](patterns/sequential-convoy-pattern.md)
39. [Sharding Pattern](patterns/sharding-pattern.md)
40. [Sidecar Pattern](patterns/sidecar-pattern.md)
41. [Static Content Hosting Pattern](patterns/static-content-hosting-pattern.md)
42. [Strangler Fig Pattern](patterns/strangler-fig-pattern.md)
43. [Throttling Pattern](patterns/throttling-pattern.md)
44. [Valet Key Pattern](patterns/valet-key-pattern.md)

---

## သတိထားရန် အချက်များ (Key Considerations)

*   **Technical Terms:** မလိုအပ်ဘဲနဲ့ နည်းပညာဆိုင်ရာ အသုံးအနှုန်း (Technical Terms) တွေကို ဗမာလို လိုက်ဘာသာပြန်မထားပါဘူး။ Cloud သမားအချင်းချင်း နားလည်တဲ့ အင်္ဂလိပ်စကားလုံးတွေကိုပဲ မူရင်းအတိုင်း ထားရှိထားပါတယ်။
*   **No Summarization:** မူရင်း Azure Architecture Center က အကြောင်းအရာတွေကို အကျဉ်းချုံးတာမျိုး မလုပ်ဘဲ၊ architectural context အပြည့်အစုံ ပါဝင်အောင် ကြိုးစားထားပါတယ်။
*   **Workload Design:** Pattern တစ်ခုချင်းစီကို [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/pillars) ရဲ့ pillars တွေဖြစ်တဲ့ Reliability, Security, Cost Optimization စတာတွေနဲ့ ဘယ်လို ဆက်စပ်မှု ရှိသလဲဆိုတာကို table တွေနဲ့ တွဲဖက် ဖော်ပြပေးထားပါတယ်။
*   **Obsidian Ready:** ဒီဖိုင်တွေအားလုံးကို [Obsidian](https://obsidian.md/) လိုမျိုး Note-taking app တွေမှာ Internal Links တွေနဲ့ စနစ်တကျ ချိတ်ဆက်ကြည့်ရှုနိုင်အောင် ပြုလုပ်ထားပါတယ်။

Cloud Architecture ပညာရပ်ကို လေ့လာလိုက်စားခြင်းဖြင့် ပိုမိုခိုင်မာပြီး စွမ်းဆောင်ရည်မြင့်မားတဲ့ system တွေ တည်ဆောက်နိုင်ကြပါစေ!
