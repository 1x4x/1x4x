# Walter · C# / .NET Systems Developer

I build web applications and REST APIs with C# and ASP.NET Core. I'm looking for a **backend or full-stack .NET role** where I can work on data modeling, API design, and automated testing.

## [Walter Bank](https://github.com/1x4x/WalterBank) · C# / ASP.NET Core / SQLite

**What happens when 1,000 requests compete for 7,490 SEK?** I built a local banking simulation to test that question. Each request tried to transfer 10 fictional SEK. In a local integration test, 749 transfers succeeded, 251 were declined, and the two accounts still held exactly 10,000 SEK combined.

The trickiest case was a retry after the account ran dry. The API checks for a previous receipt before checking the balance. Even after a restart, the caller gets the same receipt without a second debit.

[View the dashboard](https://github.com/1x4x/WalterBank/blob/main/dashboard.png) · [Read the concurrency test](https://github.com/1x4x/WalterBank/blob/main/tests/check.mjs)

## [Walter Budget](https://github.com/1x4x/29-walter-budget-saas-signalr)

I built a shared budgeting app so households can track bills together in real time. Three everyday questions shaped the backend.

**What if two people edit the budget at once?** The server saves one field at a time and uses SignalR to notify connected browsers. Two people can edit different bills without overwriting each other's work. For the same field, the last write wins.

**If rent goes up in June, what happens to May's report?** The first visit each month archives the previous budget as a read-only snapshot. May's report keeps the original rent.

**Who can change a budget?** Editors can update bills. Viewers have read-only access. The SignalR hub checks workspace permissions, and [HTTP integration tests](https://github.com/1x4x/29-walter-budget-saas-signalr/blob/main/tests/smoke.sh) cover workspace isolation, read-only sharing, and session revocation after a password change.

## More projects

| Project | What to look for |
| --- | --- |
| [Movie API](https://github.com/1x4x/21-walter-movieapi) | How I use **EF Core and SQLite** to model a movie library, query it with LINQ, and map results to REST responses. |
| [Walter Jobs](https://github.com/1x4x/walter-csharp-jobs) | A **Blazor** app for finding .NET roles, filtering listings by skill or location, and tracking applications locally in JSON. |

## Hiring for a .NET team?

[Share a role on GitHub](https://github.com/1x4x/1x4x/issues/new?title=.NET%20opportunity). A public job link and a few words about what your team is building are enough to start a conversation.
