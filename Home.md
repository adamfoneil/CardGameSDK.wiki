This is a walkthrough of lessons learned and techniques applied. As of this writing only the [Hearts](https://github.com/adamfoneil/CardGameSDK/tree/master/BlazorApp/Components/Games/Hearts) game is mostly working. The vision is to let this serve as a sandbox for developing new card games, so implementing Hearts is meant as a "customer zero" for this SDK.

# Real-time multiplayer events
A multiplayer game needs to keep state synchronized for all players in near real time. I approached this in Blazor like this:
- when players do stuff like click on a card, we need to "broadcast" the event to other active players. This is done with [EventRelay.GameStateChangedAsync](https://github.com/adamfoneil/CardGameSDK/blob/master/BlazorApp/Components/Games/Hearts/Page.razor#L192). Data about the action is stored in a queue table [EventMessage](https://github.com/adamfoneil/CardGameSDK/blob/master/AppService/Entities/EventMessage.cs).
- the [EventBackgroundService](https://github.com/adamfoneil/CardGameSDK/blob/master/BlazorApp/EventBackgroundService.cs) reads this queue and [notifies](https://github.com/adamfoneil/CardGameSDK/blob/master/BlazorApp/EventBackgroundService.cs#L34) active players that the game state has changed.
- the UI [subscribes to](https://github.com/adamfoneil/CardGameSDK/blob/master/BlazorApp/Components/Games/Hearts/Page.razor#L146) events being emitted from the `EventRelay`. When it receives an event, it [updates the UI](https://github.com/adamfoneil/CardGameSDK/blob/master/BlazorApp/Components/Games/Hearts/Page.razor#L152) as needed. Notice this uses `async void` which we are always told is [bad bad bad](https://github.com/davidfowl/AspNetCoreDiagnosticScenarios/blob/master/AsyncGuidance.md#async-void). I'm not sure there's a way around this. You need the async because database queries being run in this method. And importantly, because the page DOM update didn't come from the main UI thread, you have to call `StateHasChanged` in the thread-safe way `InvokeAsync(StateHasChanged)`. I might could avoid `async void` by declaring the event [delegate](https://github.com/adamfoneil/CardGameSDK/blob/master/BlazorApp/EventRelay.cs#L8) as a `Task` result instead of `void`. I played around with this, but it led to errors and issues. In the end, I found that `async void` worked fine for this situation.

# Debugging Experience
One thing I struggled with during development was simulating a multiplayer experience with a single logged in user. Hearts is a 4-player game (at least the variant I'm working on). Although I could launch multiple Incognito browsers and log in as different users to a single game, that is hard to do repetitively. I approached this by:
- adding a bool flag to indicate [test players](https://github.com/adamfoneil/CardGameSDK/blob/master/CardGame.Abstractions/Player.cs#L15). When starting a game, I [add human players, followed by the required number of test players](https://github.com/adamfoneil/CardGameSDK/blob/master/BlazorApp/Components/Ready/Page.razor#L134-L140).
- added an option make test players automatically play their turn. This requires having an abstract method at the [GameState level](https://github.com/adamfoneil/CardGameSDK/blob/master/CardGame.Abstractions/GameState.cs#L48) where it's possible to define what "automatic" behavior is.
- testing multiplayer events properly did require actually logging in as a second user -- there's no way to "simulate" that.

![image](https://github.com/user-attachments/assets/339dc0d7-d10b-4ab1-a308-391d0258baa1)

Validating the Hearts gameplay revealed a lot of off-by-one bugs as well as other issues that were hard to trace because it was hard to tell exactly when a problem happened. So, I had to invest a lot in visibility. I added this [StateView](https://github.com/adamfoneil/CardGameSDK/blob/master/BlazorApp/Components/Games/Hearts/StateView.razor) component to surface internal info of the game state. Whenever I ran into a problem, I would keep adding UI elements to the `StateView` to show where I thought the problem could be. Moreover, I had a situation where a problem was in a completed round, so I needed a way to [inspect the internal state of prior rounds](https://github.com/adamfoneil/CardGameSDK/blob/master/BlazorApp/Components/Games/Hearts/Score.razor#L29).

![image](https://github.com/user-attachments/assets/5c36ac21-fd77-41e2-b9a8-b22267d14dfe)

A pleasant surprise here was finding that I could use the `StateView` component embedded in a page, but also [open it as a pop up dialog](https://github.com/adamfoneil/CardGameSDK/blob/master/BlazorApp/Components/Games/Hearts/Score.razor#L68) with very little effort.

![image](https://github.com/user-attachments/assets/06da8770-6bb0-4ec6-a8fb-c61c5dd701a9)

I do use logging in a few places, but it was not as helpful as adding visibility widgets.
- I "attach" a [logger to the GameState](https://github.com/adamfoneil/CardGameSDK/blob/master/CardGame.Abstractions/GameState.cs#L9) object. Injecting wouldn't work because it would break json serialization.
- Azure's live streaming logs is really helpful at times -- you can see live in Visual Studio (or Azure portal) what the deployed app is doing.

# GitHub Commit Status
This is sort of a tangent from this project's core mission, but one thing I wanted to provide in the deployed app was an indicator of how up-to-date the application is. If there are commits in the repo not available yet in the deployed application, I want to show that. Example:

![image](https://github.com/user-attachments/assets/4df0044a-de99-4038-88bc-dccbcc4de840)

This is done with:
- [BuildInfo](https://github.com/adamfoneil/CardGameSDK/blob/master/BlazorApp/BuildInfo.cs) class, which uses [Pekspro.BuildInformationGenerator](https://github.com/pekspro/BuildInformationGenerator) to embed the latest commit hash Id -- among other info -- in the application.
- A [RepoInfo](https://github.com/adamfoneil/CardGameSDK/blob/master/BlazorApp/Components/Pages/RepoInfo.razor) component which provides a UI. This uses the latest commit Id to [determine how far behind](https://github.com/adamfoneil/CardGameSDK/blob/master/BlazorApp/Components/Pages/RepoInfo.razor#L41) the app might be, and provides a link to a compare URL on GitHub so you can see the actual changes that haven't shipped yet.
- The commit lag and compare URL are provided by a purpose-built [GitHubClient](https://github.com/adamfoneil/CardGameSDK/blob/master/BlazorApp/GitHub/GitHubClient.cs).
- To keep from spamming the GitHub API with frequent calls, I use this [CacheHelper](https://github.com/adamfoneil/CardGameSDK/blob/master/BlazorApp/Extensions/CacheHelper.cs) static class to incorporate some latency.

Example of compare output:

![image](https://github.com/user-attachments/assets/f2bf306d-580e-4007-999e-46763f5353bf)
