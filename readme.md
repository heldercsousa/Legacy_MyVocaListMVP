# MyVocaList (legacy)

> **Archived.** This is the first version of MyVocaList, a karaoke event management app, built from June to December 2025 with .NET MAUI 8.
> Development continues in a new repository: **[heldercsousa/MyVocaList](https://github.com/heldercsousa/MyVocaList)** (.NET MAUI 10).

I keep this repository public because of what it taught me. I came from years of web development, and I brought web habits into mobile. This is what went wrong, and what I do differently now.

## What I tried to build

I wanted one set of custom UI components for Android, iOS and Windows, all compliant with Material Design 3 (MD3): headers, navigation bars, a search bar, text fields, a floating action button, loading overlays and an animation system.

I built 12 XAML components, plus the behaviors and animations behind them. They grew to more than half of the UI project: about 9,900 of 18,300 lines. That is a lot of code for problems that mature libraries had already solved.

## What went wrong

**1. I worked against the UI thread.**
Each platform gives the app one main thread for the UI. My code started animation and loading work from background threads with `Task.Run`, then sent each visual change back to the main thread. By the end, the UI project had 20 `Task.Run` calls and 79 calls that dispatch to the main thread, all competing with the rendering they were supposed to help.

In some places I also blocked the main thread. This comes from [`RobustAnimationManager.cs`](View/Animations/RobustAnimationManager.cs):

```csharp
await MainThread.InvokeOnMainThreadAsync(() =>
{
    // ...
    Task.Delay(50).Wait(); // freezes the UI thread for 50 ms
});
```

At 60 frames per second, a frame has about 16 ms. This line alone costs about three frames.

**2. I treated symptoms instead of the cause.**
The app crashed on Android with `pthread_mutex_lock called on a destroyed mutex` while animations were running. I added a lifecycle manager, a global animation coordinator, forced garbage collection and thread pool limits. What finally worked was [turning the navigation bar animations off](View/Behaviors/NavBarBehavior.cs). The "anti-crash system" was a sign that the design was wrong.

**3. I built components before checking what already existed.**
Custom controls took most of my time, were hard to keep compliant with MD3, and delayed the features users would actually need.

## What I learned

- **UI elements belong to the main thread.** Keep UI work there, and keep it short.
- **Background threads are for work that isn't UI:** database, network and heavy computing. Come back to the main thread once, with the result ready.
- **Never block the main thread.** No `.Wait()`, no `.Result`, no forced garbage collection during rendering.
- **Let the platform and the framework render and animate.** Don't build a second scheduler on top of them.
- **Choose a proven component library first.** Write a custom control only when there is a real gap.
- **When a workaround needs its own workaround, question the design.**

## What I did next

On December 25, 2025, I stopped and started a new solution. The UI was rebuilt from zero, and I brought over the domain model.

For the new UI, I looked for a free library that followed MD3 and respected the platform's UI thread. I started with [UraniumUI](https://github.com/enisn/UraniumUI), later moved to DevExpress, and now use Syncfusion. The library changed, but the rule stayed the same: use proven components first.

## What is in this repository

| Folder | Content |
|---|---|
| `Domain` | Entities: people, venues, events, participation |
| `Infra` | EF Core with SQLite, repositories, migrations |
| `Services` | Business services, localization, logging |
| `View` | .NET MAUI 8 app: pages, custom components, behaviors, animations |
| `Tests` | xUnit tests, mainly for MD3 colors |
| `Docs` | Guides and changelog from that period |

Some code comments and names are in Portuguese. The new repository is entirely in English.

I was the architect and reviewer, and much of the code was written with AI assistance (Claude). The decisions described here, including the wrong ones, were mine.

## Status

Not maintained, and not recommended as a base for new work. For current code, see [MyVocaList](https://github.com/heldercsousa/MyVocaList).
