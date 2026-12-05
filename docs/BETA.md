# PA Pilot beta: for testers

Thank you for testing! The goal of this beta is to find out whether PA Pilot works on **mixers and computers other than the one it was built with** (an Allen & Heath CQ-20B on Windows), and whether the advice makes sense in real rooms.

Read the safety notes in [GETTING_STARTED.md](GETTING_STARTED.md) first: start low, wear hearing protection, and keep the limiters on.

## What to try

1. **Test mode first** (no mixer). Click through all five steps and the tools. Is anything unclear?
2. **Connect your mixer.** Does it show up? With how many inputs and outputs?
3. **Routing.** Could you get the mic, the test signal and the reference working? Which menus did you use? This is the most valuable feedback, because it goes into the routing guide for your mixer.
4. **A real tuning** with 2–3 positions. Do the suggestions match what you hear? Did you use them? Did the check measurement get closer to the target?
5. **Phone remote**, the **L/R check** and the **sub/top** tool, if you have the chance.

## How to report

Please include:

- **Mixer** (model and firmware), **computer** (Windows/Mac version) and the **PA Pilot version** (shown under **?**).
- **Diagnostics:** press **?** → **Copy diagnostics** and paste the text.
- **What you did, what you expected and what happened.** A screenshot helps.
- For tuning feedback: the **PDF report** (saved in *Documents/PA Pilot/Rapporter*) and a few words about how it sounded.

The report and diagnostics contain no personal data, only device names, settings and measurements. Check before you share them anyway.

## Known limitations

- Only tested thoroughly with an Allen & Heath CQ-20B. Other mixers may need routing that isn't described yet.
- The app is **not code-signed**, so Windows and macOS warn about it on the first start (see *Install* in the guide).
- A cheap measurement mic without a calibration file is fine for bass and mids, but less reliable for the top octave.
- The advice assumes a typical speech/worship-band PA. Very large line-array systems with their own system processor are better tuned with that processor's tools.

## Updates

PA Pilot checks for new versions when it starts. If one exists, an orange **New version** button appears in the bottom left. Your settings and projects are kept when you update.
