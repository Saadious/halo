<div align="center">

# Halo

**A music bar for Windows, in glass and light.**<br>
Spotify, Apple Music, YouTube and internet radio, always one glance away.

<img src="images/bar.png" alt="The Halo bar: cover, title, controls, volume and search" width="880">

Press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>H</kbd> to open it, or pick your own shortcut.

</div>

## What it does

- **One bar for everything.** Search, play and queue music from Spotify, Apple Music and YouTube, or listen to any internet radio. Like songs with the heart, even from the search. The bar hides by itself, comes back when your mouse rests at the edge of the screen, and goes where you drag it.
- **Music that goes on.** Songs fade into each other, and a right click on a song starts a radio of songs like it. The queue shows what comes next, to play, reorder or take out, and **Mix** puts it in an order that flows, by tempo and energy. Paste a link in the search, and it plays at once; one you just copied is already offered there.
- **Your moods.** Gather songs under a name, such as Chill, Drive or Hype, and start them on Spotify, Apple Music or YouTube. Halo can add songs like yours, and learns which ones you like.
- **Listen together.** Open a room, send its code, and every song starts for everyone at the same time, each on their own service and account. Everyone can add songs, and the host can let a friend choose the music.
- **Friends.** See what they listen to from the bar, and join them with one click.
- **A full screen view.** Synced lyrics, the queue, album covers and a background that moves with the music.
- **Made for games.** <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>H</kbd> opens Halo anywhere, even over your game, new songs announce themselves where you want on the screen, and soft lights around the screen follow the music, the game or the colors on screen. In FiveM, they follow the music of the server when there is some, and yours otherwise. The music can go lower when someone talks in Discord or TeamSpeak.
- **A music journal.** What you listened to, day by day, in the colors of the covers. It stays on your PC.

<img src="images/full-screen.jpg" alt="The full screen view, with the queue, the albums and the lyrics">

<table>
<tr>
<td width="50%"><img src="images/search.png" alt="The search, opened under the bar"></td>
<td width="50%"><img src="images/journal.jpg" alt="The music journal of a month"></td>
</tr>
<tr>
<td align="center">Search without leaving what you are doing</td>
<td align="center">Your month in colors</td>
</tr>
<tr>
<td><img src="images/queue-in-order.png" alt="The queue with Mix on: the tempo of each song shows"></td>
<td><img src="images/mood-chill.png" alt="A mood, with your songs and those added by Halo"></td>
</tr>
<tr>
<td align="center">What comes next, in an order that flows</td>
<td align="center">A mood, with your songs and more like them</td>
</tr>
</table>

<div align="center">
<img src="images/together.png" alt="Three people listening together, each on their own service" width="760"><br>
Listening together, each on their own service
</div>

<div align="center">
<img src="images/friends.png" alt="The friends, and what each of them listens to" width="760"><br>
Your friends, and what they listen to
</div>

<div align="center">
<img src="images/announcement.png" alt="The announcement of a new song"><br>
A new song says hello, even in a game
</div>

## Get it

1. Download the latest **Halo zip** from the [Releases](../../releases/latest) page.
2. Right-click it, then **Extract All**, and put the folder where it will stay.
3. Open `HaloDesktop.exe`, and choose the shortcut that opens Halo: **Ctrl + Alt + H**, unless you prefer another one.
4. The `README.txt` beside it explains how to connect Spotify, Apple Music and YouTube.

> Windows may say "Windows protected your PC", because the app doesn't have a paid certificate. If you trust it, click **More info**, then **Run anyway**.

**You need** Windows 11 or an up-to-date Windows 10, 64-bit. Halo is free.

## Connect your music

Open the search with the magnifier, then pick a logo. Halo shows the steps the first time.

| | What you need | Good to know |
|---|---|---|
| **Spotify** | The Spotify app, and a Premium account to create your own free Client ID | Without connecting, play, pause and next still work |
| **Apple Music** | A subscription, or only an excerpt of each song plays | The Apple Music app isn't needed. The heart changes your favorites at Apple |
| **YouTube** | Nothing to play a link; your own free key to search by name | 100 searches a day, set by Google |
| **Radio** | The link of the stream | Add it with the **+** button |

> Apple Music plays through Apple's own website, in a way Apple didn't plan: a change there can break it until the next update.

## Keys in the full screen view

<kbd>Space</kbd> play or pause · <kbd>←</kbd> <kbd>→</kbd> previous or next · <kbd>↑</kbd> <kbd>↓</kbd> volume · <kbd>M</kbd> mute · <kbd>L</kbd> lyrics · <kbd>Q</kbd> queue · <kbd>J</kbd> journal · <kbd>F</kbd> full screen

## Updates

Halo tells you when a new version is out, and installs it in one click. You can also look for one yourself: settings, **General**, **Check now**. Your settings, accounts, likes and radios are kept.

Every version is signed: Halo refuses anything that doesn't come from its author.

## Privacy

- No Halo account, no ads, no tracking. Your settings, keys and journal stay on your PC.
- You sign in to Apple Music on Apple's own page: Halo never sees your password.
- Halo talks to the services you use, to LRCLIB for lyrics, to Apple for covers and video excerpts, and to GitHub once a day for updates. When you start a radio in Spotify or Apple Music, the name of the artist goes to Deezer, which tells similar artists. With Mix on, the titles and artists of the queue go there too, for their tempo; and when you ask for more songs in a mood, its name and a few of its songs.
- Halo looks at what you copied only when you open the search. If it's a link from Spotify or YouTube, it asks that service its name.
- When you listen together, no sound is sent: only the song, the time it starts, your names and your services, locked with the code of the room. They go through a free relay, ntfy.sh, which sees your IP address, like the time servers of Cloudflare and Microsoft that keep everyone in step.
- Friends are added only when both accept. They see the song you listen to, unless you turn it off in the settings, **General**. It goes through the same relay, locked, and Halo stays connected to it once you have a friend.
- To lower the music when someone talks, Halo looks for the pitch of a voice in the sound of your Discord or TeamSpeak call, on your PC only: nothing is understood, recorded or sent.
- The colors of your screen and the sound of your game are read on your PC only: nothing is recorded or sent.

## Something wrong?

Tell what happened in the [Issues](../../issues), with your version of Halo: it's in the settings, **General**. Never post your keys or your `HaloRs` folder there.

**To uninstall:** turn off **Start with Windows** in the settings, quit Halo from its icon near the clock, then delete its folder and `%LOCALAPPDATA%\HaloRs`.

## Credits

The Apple Music integration is based on an idea from [Neon Player](https://github.com/JustH04X/neon-player), by [JustH04X](https://github.com/JustH04X): playing music through Apple's own web player, in a hidden page. Thank you!

---

<div align="center">
made by saadious<br>
<sub>Halo isn't affiliated with Spotify, YouTube, Google or Apple. The names, songs, artists and covers in these images are invented.</sub>
</div>
