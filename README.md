# Arabic .NET Roadmap | خارطة طريق دوت نت

مسار مرتب خطوة بخطوة لتتعلم تطوير الـBackend بـ C#‎ و ASP.NET Core، من الصفر لحد ما تبقى جاهز للشغل.

كل رابط في المسار اتفتح واتأكد إنه شغال. المصادر الأساسية من توثيق Microsoft الرسمي لأنه الأحدث والأدق، ومعاه قنوات عربية معروفة تشرح نفس المواضيع بالعربي.

> المسار مش بديل لمشروع حقيقي. كل مرحلة فيها مشروع صغير، اعمله بإيدك قبل ما تنتقل للي بعده.

## إزاي تستخدم المسار

1. امشي بالترتيب. كل مرحلة بتبني على اللي قبلها.
2. في كل مرحلة اقرأ المصدر الرسمي، وشوف فيديو عربي لو حبيت تسمع الشرح بلغتك.
3. اعمل مشروع المرحلة وارفعه على GitHub.
4. انتقل لما تقدر تشرح المرحلة لحد تاني بدون ما تفتح المصدر.

نسخة ‎.NET: استخدم آخر إصدار LTS أو أحدث. أغلب المفاهيم ثابتة بين الإصدارات.

---

## المرحلة 0: الأدوات

- Git و GitHub: [Pro Git (الكتاب الرسمي)](https://git-scm.com/book/en/v2)
- محرر الكود: Visual Studio أو VS Code أو Rider
- نزّل ‎.NET SDK من [dotnet.microsoft.com/download](https://dotnet.microsoft.com/download) وجرب `dotnet --version`

**مشروع:** اعمل repo على GitHub وارفع عليه أول تطبيق Console بـ `dotnet new console`.

## المرحلة 1: أساسيات C#‎

- بالعربي: [Get started with C#‎ (Microsoft Learn بالعربي)](https://learn.microsoft.com/ar-sa/training/paths/get-started-c-sharp-part-1/)
- بالعربي: [كورس C#‎ التأسيسي مع شهادة Microsoft على freeCodeCamp](https://www.freecodecamp.org/arabic/learn/foundational-c-sharp-with-microsoft)
- رسمي: [A tour of C#‎](https://learn.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/)
- رسمي: [توثيق لغة C#‎](https://learn.microsoft.com/en-us/dotnet/csharp/)

تتعلم: المتغيرات والأنواع، الشروط والحلقات، الدوال، المصفوفات والـcollections، التعامل مع الأخطاء (exceptions).

**مشروع:** برنامج Console لإدارة قايمة مهام يحفظ بياناته في ملف JSON.

## المرحلة 2: OOP والتصميم

- رسمي: [Object-oriented programming في C#‎](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/tutorials/oop)
- رسمي: [Framework Design Guidelines](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/)

تتعلم: Classes و Interfaces، Inheritance و Polymorphism، Encapsulation، مبادئ SOLID، Dependency Injection كفكرة.

**مشروع:** نظام حجز بسيط (مكتبة، عيادة، أو ملعب) بكلاسات واضحة وبدون أي واجهة.

## المرحلة 3: C#‎ المتقدم

- رسمي: [LINQ](https://learn.microsoft.com/en-us/dotnet/standard/linq/)
- رسمي: [Asynchronous programming (async/await)](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/)

تتعلم: LINQ، async/await و Task، Generics، Delegates و Events، الـrecords و pattern matching.

**مشروع:** ارجع لمشروع المرحلة 2 وحوّله لـasync واستخدم LINQ في كل الاستعلامات.

## المرحلة 4: قواعد البيانات و EF Core

- رسمي: [SQL Server documentation](https://learn.microsoft.com/en-us/sql/sql-server/)
- رسمي: [Entity Framework Core](https://learn.microsoft.com/en-us/ef/core/)
- رسمي: [EF Core performance](https://learn.microsoft.com/en-us/ef/core/performance/)
- بالعربي: قناة [DevCreed](https://www.youtube.com/c/DevCreed) فيها سلسلة Entity Framework Core بالعربي

تتعلم: SQL الأساسي (SELECT, JOIN, GROUP BY)، تصميم الجداول والعلاقات، Migrations، الـtracking و AsNoTracking، مشكلة N+1.

**مشروع:** وصّل مشروع المرحلة 2 بقاعدة بيانات حقيقية بـEF Core مع Migrations.

## المرحلة 5: ASP.NET Core Web API

- رسمي: [ASP.NET Core documentation](https://learn.microsoft.com/en-us/aspnet/core/)
- رسمي: [Tutorial: Create a minimal API](https://learn.microsoft.com/en-us/aspnet/core/tutorials/min-web-api)
- رسمي: [Web API في ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/web-api/)
- رسمي: [Middleware](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/middleware/)
- رسمي: [Dependency injection](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection)
- رسمي: [Configuration](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/)
- بالعربي: قناة [Passionate Coders](https://www.youtube.com/@PassionateCoders)

تتعلم: HTTP و REST، الـRouting، Model binding و Validation، Middleware، DI، الإعدادات، معالجة الأخطاء.

**مشروع:** API كامل (CRUD + بحث + ترقيم صفحات) فوق قاعدة البيانات من المرحلة 4.

## المرحلة 6: الأمان

- رسمي: [Authentication في ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/)
- رسمي: [JWT bearer authentication](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/jwt-authn)

تتعلم: الفرق بين Authentication و Authorization، JWT، الأدوار والـpolicies، تخزين كلمات المرور بشكل آمن، أساسيات OWASP.

**مشروع:** أضف تسجيل دخول وصلاحيات (Admin / User) للـAPI.

## المرحلة 7: الاختبارات

- رسمي: [Testing في ‎.NET](https://learn.microsoft.com/en-us/dotnet/core/testing/)
- رسمي: [Integration tests في ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/test/integration-tests)
- أداة: [xUnit](https://xunit.net/)

تتعلم: Unit tests، Mocking، Integration tests بـWebApplicationFactory، تغطية الكود.

**مشروع:** اكتب اختبارات لأهم 10 endpoints في API بتاعك.

## المرحلة 8: الجودة والإنتاج

- رسمي: [Logging](https://learn.microsoft.com/en-us/dotnet/core/extensions/logging)
- رسمي: [Observability مع OpenTelemetry](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/observability-with-otel)
- رسمي: [Caching](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/overview)
- رسمي: [Docker لـ‎.NET](https://learn.microsoft.com/en-us/dotnet/core/docker/introduction)
- رسمي: [CI على GitHub Actions لمشاريع ‎.NET](https://docs.github.com/en/actions/use-cases-and-examples/building-and-testing/building-and-testing-net)
- رسمي: [نشر تطبيق ‎.NET على Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/quickstart-dotnetcore)

تتعلم: Structured logging، Health checks، Caching، Docker، CI/CD، النشر على السحابة.

**مشروع:** حط الـAPI في Docker، اعمل له CI على GitHub Actions، وانشره أونلاين.

## المرحلة 9: بعد الأساسيات (اختار اللي يناسبك)

| المسار | المصدر |
| --- | --- |
| Real-time | [SignalR](https://learn.microsoft.com/en-us/aspnet/core/signalr/introduction) |
| واجهات بـC#‎ | [Blazor](https://learn.microsoft.com/en-us/aspnet/core/blazor/) |
| تطبيقات موبايل وديسكتوب | [‎.NET MAUI](https://learn.microsoft.com/en-us/dotnet/maui/) |
| MVC و Razor | [Tutorial: Get started with MVC](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/start-mvc) |
| Microservices | [‎.NET Microservices: Architecture for Containerized ‎.NET Applications](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/) |
| مشروع مرجعي كبير | [dotnet/eShop](https://github.com/dotnet/eShop) |

---

## مصادر عربية تانية

- [Microsoft Learn بالعربي: توثيق ‎.NET](https://learn.microsoft.com/ar-sa/dotnet/)
- قناة [Hassouna Academy](https://www.youtube.com/user/HassounaAcademy)
- [MoARABY/‎.NET-Roadmap](https://github.com/MoARABY/.NET-Roadmap): قايمة كورسات عربية مرتبة بمراحل

## خرائط بالإنجليزي للمقارنة

- [roadmap.sh: ASP.NET Core](https://roadmap.sh/aspnet-core)

## مشاريع مفتوحة المصدر عربية ومرتبطة

- [EgyptianId](https://github.com/AhmedMohamedGaber/egyptian-id-dotnet): مكتبة ‎.NET للتحقق من الرقم القومي المصري
- [dotnet-skills](https://github.com/AhmedMohamedGaber/dotnet-skills): ملفات skills لمساعدات الكود بالذكاء الاصطناعي في مشاريع ‎.NET

## ساهم معانا

المسار لسه بيكبر. لو لقيت رابط مكسور، مصدر أحسن، أو مرحلة ناقصة، افتح issue أو PR. اقرا [CONTRIBUTING.md](CONTRIBUTING.md) الأول.

## الرخصة

MIT
