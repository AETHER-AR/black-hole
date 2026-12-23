# Black Hole in Your Room

![A black hole tears Saturn apart](images/black-hole.jpg)

A star is born over your open hand. You crush it into a black hole, and it eats the room you are standing in.

A PC VR showcase for **Meta Quest 3**, about 2.5 minutes long. It uses your own hands and your own real room.

**You need a Windows PC: it does not run on the Quest alone.**

## What you need

- A Meta Quest 3 connected with **Quest Link** (cable or Air Link)
- A Windows 10/11 gaming PC with a strong graphics card. Tested on an RTX 5080 only, slower cards may stutter.
- The **Meta Horizon Link** app on your PC

## Set up once

1. **On your PC**, open Meta Horizon Link:
   - *Settings > General*: turn on **Unknown sources**
   - *Settings > Developer* (called *Beta* in some versions): turn on **Developer Runtime Features**, **Passthrough over Meta Horizon Link** and **Spatial Data over Meta Horizon Link**
2. **On your Quest**, without Link: open Settings, search for **Space setup** and scan your room. Already done? Skip it.

**No Developer or Beta page?** Meta shows it only to developer accounts. That's free: sign up at [developers.meta.com](https://developers.meta.com/horizon/) with the same Meta account, then restart Meta Horizon Link.

## Install and play

1. Download **`Black-Hole-1.0.0.zip`** from **[Releases](../../releases/latest)** and unpack it. There is nothing to install.
2. Put on your Quest and start Quest Link.
3. Double-click **`Start Black Hole (VR).cmd`**.
4. Put the controllers down and open your hand, palm up.
5. When the star is full, make a fist. Then just look around.

No headset at hand? **`Preview on monitor.cmd`** plays it on your screen. Hold the right mouse button to look around, press Esc to quit.

## Your room

![The room breaks open](images/room.jpg)
*Rendered in a grey test room. In the headset, these are your own walls.*

The app reads the scan stored on **your** Quest and breaks **your** walls. No room comes with the download, and the app doesn't save or send your scan.

If something is missing, the app tells you what it is and how to fix it. You can always play anyway:

| You see | What it means |
|---|---|
| Room found | All good, the cracks follow your real walls. |
| This room isn't scanned yet | Do the room scan above. Until then a standard room size is used. |
| You're not in a scanned room | You scanned another room. Go there, or scan this one too. |
| Your room scan is switched off | Turn on *Spatial Data over Meta Horizon Link* on your PC. |
| Can't see your real room? | Turn on the three switches above. Until then you play in the dark. |
| Can't see your hands | Put the controllers down and hold one hand in front of you. |
| No headset found (on the monitor) | Start Quest Link first, then the app. |

## If something does not work

- **Windows shows a warning:** the app isn't signed. Click *Run*, or *More info > Run anyway* if the window is blue.
- **Nothing happens at all:** Windows 11 *Smart App Control* can block unsigned apps. Check *Windows Security > App & browser control > Smart App Control settings*. If it is on, the app can't run. Turning it off lowers Windows' protection, so that's your call.
- **A dark, slightly offset shadow behind things:** Link sends transparency at a low resolution. Double-click **`Optional - Fix dark edges.cmd`** and restart your PC. It changes one Link setting for your Windows user, and you can undo it the same way.
- **Feeling dizzy?** Take off the headset. The flight is intense, playing seated helps.
- **Anything else:** [open an issue](../../issues/new) or write to **contact@aether-xr.com**.

## Credits

- Music: "Echoes of Time v2" and "Ossuary 6 - Air" by Kevin MacLeod (incompetech.com), licensed under [Creative Commons: By Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Edited for this showcase.
- Star map: NASA/Goddard Space Flight Center Scientific Visualization Studio, Deep Star Maps 2020
- Saturn: NASA
- Sound effects: Sonniss GDC Game Audio Bundle

Made by AETHER: [YouTube](https://www.youtube.com/@AE.T.HE.R) · [Instagram](https://www.instagram.com/ae.t.he.r/). Not affiliated with or endorsed by Meta or NASA.
