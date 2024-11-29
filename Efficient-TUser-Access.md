Here's my approach to safe and efficient user profile data. The basic idea is determine the current user in the root element of the application and cascade it downward. All components have to rely on the "cascading parameter" and won't query user profile info on their own.

1. `TUser` defined as [ApplicationUser](https://github.com/adamfoneil/CardGameSDK/blob/master/AppService/Entities/ApplicationUser.cs)
2. Create a service to access the `TUser` from Http context: [CurrentUser.cs](https://github.com/adamfoneil/CardGameSDK/blob/master/BlazorApp/CurrentUser.cs), add to service container during [startup](https://github.com/adamfoneil/CardGameSDK/blob/master/BlazorApp/Program.cs#L30).
3. Create component that uses `CurrentUser` service: [CurrentUserProvider.razor](https://github.com/adamfoneil/CardGameSDK/blob/master/BlazorApp/Components/CurrentUserProvider.razor)
4. Enclose the whole application tag in the `CurrentUserProvider` component: [Routes.razor](https://github.com/adamfoneil/CardGameSDK/blob/master/BlazorApp/Components/Routes.razor#L2)
5. Add a cascading parameter to components that need `TUser` access, for example [Hearts.razor](https://github.com/adamfoneil/CardGameSDK/blob/master/BlazorApp/Components/Games/Hearts/Page.razor#L129-L130)

In this way, `TUser` state is never ambiguous, and queried only once until there's a hard refresh. We never need to rely on caching, cookies, or session.