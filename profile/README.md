<div align="center">

<img src="https://hassanragai.dev/uikit/brand/logo/ribbon-128.png" alt="ZhEaIsNsAaBn ribbon" width="72" height="72">

# ZhEaIsNsAaBn

### .NET libraries, real-time market data, and developer tools

**Built in Egypt. Aimed at Europe and the USA.**

🌐 [hassanragai.dev](https://hassanragai.dev) &nbsp;·&nbsp; 📊 [Build Reports](https://hassanragai.dev/BuildReports/) &nbsp;·&nbsp; 📚 [Documentation](https://hassanragai.dev/Documentations/) &nbsp;·&nbsp; 👤 [Hassan Mohamed Ragai](https://github.com/HASSANRAGAI)

</div>

---

## What we build

ZhEaIsNsAaBn is the home of Hassan Mohamed Ragai's .NET work — reusable libraries, a real-time market-data platform, and the tooling around them. One brand kit, one set of standards, every project held to the same bar.

| Project | What it is | Stack |
| --- | --- | --- |
| **MarketPulse** *(private, in development)* | Real-time market-data platform. One goal: reduce the time from receiving a change to the client receiving the data. O(1) candle engine, weighted sharding, Redis Pub/Sub, SignalR. | C#, .NET, Redis, PostgreSQL, SignalR |
| **ZhEaIsNsAaBn.Essentials** | Building blocks for any .NET app — result types, API responses, exception handling, Serilog logging, OpenAPI basics. | C#, .NET, NuGet |
| **ZhEaIsNsAaBn.Sql** *(private, in development)* | Neutral data layer — ADO.NET query model with SQL Server and PostgreSQL dialects, plus DataQuery: JSON queries with catalog, joins, and validation. | C#, ADO.NET, EF Core, SQL Server, PostgreSQL |
| **ZhEaIsNsAaBn.UiKit** *(private, in development)* | Shared brand kit — Sunset ribbon, palette, and themes, so every site and report looks like one product. | CSS, Cloudflare Pages |
| **BuildReports & Documentations** | Every build, test run, and API doc, published and versioned — Dev, UAT, Prod. | GitHub Actions, Cloudflare Workers, DocFX |

Essentials is public, and [ZhEaIsNsAaBn.LayerResponse 0.9.0](https://www.nuget.org/packages/ZhEaIsNsAaBn.LayerResponse) is live on NuGet — a result pattern with coded, localizable errors and zero dependencies. Package docs live at [hassanragai.dev/Documentations](https://hassanragai.dev/Documentations/), build reports at [hassanragai.dev/BuildReports](https://hassanragai.dev/BuildReports/).

## History

The library line did not start in 2026. Its earlier generations are public, archived as-is with original 2020–2021 commit history:

- **2020** — [Exceptions](https://github.com/ZHEAISNSAABN/ZhEaIsNsAaBn.Exceptions/tree/history/azure-devops) (`Try`/`Return<T>`, the result wrapper LayerResponse descends from), [AutoMap](https://github.com/ZHEAISNSAABN/ZhEaIsNsAaBn.AutoMap), [Cache](https://github.com/ZHEAISNSAABN/ZhEaIsNsAaBn.Cache), [EFChangeNotification](https://github.com/ZHEAISNSAABN/ZhEaIsNsAaBn.EFChangeNotification)
- **2021** — [Extensions](https://github.com/ZHEAISNSAABN/ZhEaIsNsAaBn.Extensions/tree/history/azure-devops-2021), the umbrella generation that unified them
- **2026** — Libraries.V1 matured the design; Essentials re-cuts its web core, starting with LayerResponse 0.9.0 on NuGet

## How we work

- **Latency first.** For real-time data, the time to the client matters more than startup time or machine cost.
- **Measure, don't guess.** BenchmarkDotNet, same scenario and same load every time, so numbers are comparable across versions.
- **Live-path data is dropped, counted, logged, and notified** — never thrown, never silently swallowed.
- **Honest numbers only.** A design capacity is a design capacity; a shipped result is a shipped result.
- **Dev → UAT → Prod.** Every change goes in as a feature branch with a pull request. No direct pushes to a release branch.

## Brand

Sunset is the house style: amber `#FBBF24` → orange `#FB923C` → rose `#FB7185`, on a dark surface. The ribbon is the primary mark. The full kit — palette, themes, and loader — lives in **ZhEaIsNsAaBn.UiKit** and is served from [hassanragai.dev/uikit](https://hassanragai.dev/uikit/).

## Who is behind it

**[Hassan Mohamed Ragai](https://github.com/HASSANRAGAI)** — Senior .NET Developer, 8+ years, currently at ISTD (outsourced to ACIG). Previously ArabFinance, PaxeraHealth, Link Development, and Watheeqa Securities. Open to remote work in Europe and the USA, relocation later.

- 🌐 [hassanragai.dev](https://hassanragai.dev)
- 💼 [linkedin.com/in/hassanragai](https://www.linkedin.com/in/hassanragai)
- ✉️ [hassan.mohamed.ragai@gmail.com](mailto:hassan.mohamed.ragai@gmail.com)
