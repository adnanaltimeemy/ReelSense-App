# ReelSense User Guide

*Version 1.1 · 9 December 2026*

ReelSense finds films that fit your life by combining what's trending with your hobbies, lifestyle and mood, and tells you why each one was picked. It works on iPhone and iPad (iOS 17 or later).

## Getting started

Setup takes about a minute and happens once. You can change every answer later in Profile.

1. **Welcome.** Tap *Get started*. You can add your first name so ReelSense can greet you.
2. **Hobbies.** Pick at least one of 18, such as Cooking, Cars & Racing or Science & Space. The more you pick, the sharper the picks.
3. **Lifestyle.** Choose how you live and watch, for example Commuter, Parent or Night Owl. This shapes film length, tone and intensity.
4. **Moods and watch time.** Pick the feelings you usually want (Feel-good, Thrilling, Cosy…), your typical watch time, and whether to *Keep it gentle*. Tap *Show my movies*.

On iPhone you'll then see five tabs along the bottom: For You, Trending, Discover, Watchlist and Profile. On iPad the same sections appear in a sidebar on the left.

## Finding films

| Screen | What you'll find | Best for |
| --- | --- | --- |
| **For You** | *Tonight's Pick* at the top, then rows: *Trending & made for you*, *Because you love [hobby]*, rows for each lifestyle, and *Hidden gems* | Opening the app and choosing quickly |
| **Trending** | A ranked chart of what's popular. Switch between *Everyone* (pure popularity) and *For me* (popularity blended with your match) | Seeing what people are talking about |
| **Discover** | Filters for vibe (mood), time available (80–200 min) and hobby, with a results grid and a count | A specific night, such as "something funny under 100 minutes" |

On Discover, tap **Surprise me** to jump to a random film from the top matches, or **Reset** to clear the filters. On For You and Trending, pull down to refresh trends.

Every poster shows a **match %** in the top corner. Films in this week's top 10 also show their **#rank**.

## The film page

Tap any poster to open its page. It shows the year, runtime, genres, trend level and a short story summary.

**Why it's for you** lists the reasons behind the pick, for example "Speaks to your love of Cooking", "#3 trending this week" or "Short enough to finish on your commute". If a film is long or intense for your settings, you'll see a heads-up here too.

| Button | What it does |
| --- | --- |
| Watchlist (bookmark) | Saves the film to your Watchlist; tap again to remove |
| Watched (tick circle) | Marks it watched, so it stops appearing in recommendations |
| Thumbs up | "More like this": boosts films with similar hobbies and moods |
| Thumbs down | "Less like this": hides the film and lowers similar ones |
| Share (top right) | Sends the title and your match % through the iOS share sheet |

Scroll down for **More like this**, a row of films that share its hobbies, moods or genres.

## Watchlist and Profile

**Watchlist** has two sections: *To watch* and *Watched*. Tap a film to open it. Swipe left to remove it, or swipe right to mark it watched (or unwatched).

**Profile** is where you change anything you set up:

- **Header:** tap your name to edit it. The line below counts your hobbies, lifestyles and moods.
- **Hobbies & Interests** and **Moods:** tap tiles to turn them on or off. Selected tiles show an amber outline and a tick, and the badge shows how many are on (for example "3 of 18").
- **Lifestyle:** tap rows to turn them on or off. Each row has a short description of what it changes.
- **Viewing Habits:** set your typical watch time (Under 100 min, Up to ~2 hours, Any length) and the *Keep it gentle* switch.
- **Taste Feedback:** see how many films you've liked, passed on and watched, and clear your ratings.
- **Reset ReelSense:** erases your profile, watchlist, ratings and TMDB token, and takes you back to setup.

Changes apply straight away. For You and Discover update the next time you open them.

## Live trends with TMDB (optional)

Out of the box, ReelSense uses a built-in snapshot of popular films. Connect a free TMDB (The Movie Database) account to get this week's real trending list, real posters and exact runtimes.

1. Sign up free at themoviedb.org, then open Settings → API and request an API key.
2. Copy the **API Read Access Token** (the long one). The shorter v3 API key also works.
3. In ReelSense, open Profile → Live Trends, paste it and tap **Connect**.

The status line changes to a green dot with "Live trends · updated just now". Trends refresh about every 6 hours, or whenever you pull down on For You or Trending. To stop, tap **Disconnect**.

Your token is stored in the iOS Keychain, and only trend requests are sent to TMDB. Your profile and lists never leave the device. See the ReelSense Privacy Policy for details.

## Where to watch

Once TMDB is connected, every film page has a **Where to watch** card showing which services have it in your country, grouped into Stream, Rent and Buy. Tap **See all options** to open the full list in your browser.

To get the most out of it:

1. Open Profile → **My Streaming Services** and tick the services you subscribe to (Netflix, Prime Video, Disney+, Apple TV, NOW, BBC iPlayer, ITVX, Channel 4, Paramount+, Sky Go, MUBI).
2. Check **Country** is right. It starts as your iPhone's region; change it if you're travelling.
3. Your services are then marked **YOURS** on film pages, posters show **On Netflix** (or similar), and For You gains a **Ready to stream** row.
4. In Discover, turn on **Only on my services** to see just the matches you can watch tonight.

Availability comes from JustWatch via TMDB and is refreshed about once a day. Catalogues change often, so a film can occasionally appear or disappear between checks.

## Tips and FAQ

**How is the match % worked out?** It blends five things: your hobbies (35%), mood (20%), lifestyle fit (20%), how much the film is trending (15%) and whether it fits your watch time (10%). Acclaimed films get a small boost. With *Keep it gentle* on, intense films drop down.

**My recommendations feel off.** Add a few more hobbies and moods in Profile, and use thumbs up and down on a handful of films. Every rating shifts the results.

**A film I've seen keeps appearing.** Open it and tap the Watched tick. Watched and thumbs-down films are removed from recommendations.

**Discover says "No matches".** Remove a filter or drag the time slider to a longer runtime.

**The status line says TMDB rejected the token.** Check you pasted the full token with no spaces, then tap Update. If it still fails, create a new token on themoviedb.org.

**Some runtimes show a "~".** That means the runtime is an estimate because TMDB didn't return one. It's corrected on the next refresh when available.

**Does it work offline?** Yes. Everything works offline using the built-in catalogue and the last trends you downloaded.

**A film says it's on a service but I can't find it.** Streaming catalogues change often and the data refreshes about once a day. Tap See all options on the film page to check the latest.

**Ready to stream is empty.** Make sure you've ticked your services and connected TMDB in Profile. The row fills in as ReelSense checks your top matches, which takes a few seconds the first time.

**How do I start again?** Profile → Reset ReelSense.
