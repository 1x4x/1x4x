# Walter · C# / .NET Systems Developer

I build APIs and web apps with **C#, ASP.NET Core, and SQL**. I’m looking for a **backend or full-stack .NET role** where I can work on data modeling, reliability, and automated testing.

[Banking simulation](#walter-bank) · [Shared budgets](#walter-budget) · [Job tracker](#walter-jobs) · [Get in touch](#get-in-touch)

## Walter Bank

**What happens when 1,000 requests compete for 7,490 SEK?**

I built a banking simulation to test what happens when requests arrive together or get sent twice. Each transfer creates one SQLite record. A SQL view turns it into two matching ledger entries, one debit and one credit.

[![Walter Bank in dark mode showing a replayed transfer and a balanced ledger](https://raw.githubusercontent.com/1x4x/WalterBank/main/dashboard.png)](https://github.com/1x4x/WalterBank)

### Two tests against the same ledger

First, I sent 50 identical requests to transfer 10 fictional SEK. The first moved the money. The other 49 returned the same receipt. That left 7,490 SEK in the source account for the next test, where 1,000 distinct requests each tried to move 10 SEK.

![Test results. 749 of 1,000 competing transfers posted and 251 were declined. Of 50 identical requests, one posted and 49 returned the original receipt.](assets/transfer-results.svg)

The source account finished at **0 SEK**, and the two accounts still held **10,000 SEK** in total. After restarting the server, I retried the first request. It still returned the original receipt because the API checks for a previous transfer before checking available funds.

[Explore Walter Bank](https://github.com/1x4x/WalterBank) · [Read the C# implementation](https://github.com/1x4x/WalterBank/blob/main/Program.cs) · [Run the tests](https://github.com/1x4x/WalterBank/blob/main/tests/check.mjs)

## Walter Budget

**How can two people edit a budget without overwriting each other’s work?**

I built a shared budgeting app that saves one field at a time. SignalR tells connected browsers when to refresh. Two people can update different bills independently. If both edit the same amount, the last write wins.

[![Walter Budget dashboard with shared budgets, expenses and balances in SEK](https://raw.githubusercontent.com/1x4x/29-walter-budget-saas-signalr/main/docs/dashboard.jpg)](https://github.com/1x4x/29-walter-budget-saas-signalr)

The first visit each month saves a read-only snapshot of the previous budget. When rent changes in June, May’s report still shows what the household paid.

[Explore Walter Budget](https://github.com/1x4x/29-walter-budget-saas-signalr) · [See the access control and month rollover tests](https://github.com/1x4x/29-walter-budget-saas-signalr/blob/main/tests/smoke.sh)

## Walter Jobs

I built a **Blazor** workspace for finding .NET roles and tracking applications. I can filter listings by skill, company, or location and save a shortlist locally. JSON files keep the app easy to run without a database server.

[![Walter Jobs showing saved demo listings, application status and JSON export](https://raw.githubusercontent.com/1x4x/walter-csharp-jobs/main/docs/screenshots/saved-jobs.jpg)](https://github.com/1x4x/walter-csharp-jobs)

[Explore Walter Jobs](https://github.com/1x4x/walter-csharp-jobs) · [See my Movie API for EF Core, SQLite, and LINQ examples](https://github.com/1x4x/21-walter-movieapi)

## Get in touch

Hiring a .NET developer? [Share a public job link on GitHub](https://github.com/1x4x/1x4x/issues/new?title=.NET%20opportunity) and tell me what your team is building.
