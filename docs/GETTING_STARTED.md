# PA Pilot: getting started

PA Pilot measures your PA from a few places in the room and suggests EQ you can type straight into your digital mixer: up to 6 parametric bands (mostly cuts), or a 31-band graphic EQ. It also helps with sub/top alignment, delay speakers and a left/right check.

> **Beta.** PA Pilot is made by a volunteer sound engineer with help from AI. So far it has only been tested thoroughly with an **Allen & Heath CQ-20B**. Please read the safety notes below before your first measurement.

## Safety and liability

- **Your hearing.** The test signal can get very loud. Always start low, wear hearing protection at high levels, and warn people in the room before you measure.
- **The speakers.** The test signal covers the whole frequency range. Keep the speaker processing and limiters on, and don't measure louder than you need to. Be especially careful with tweeters and subs.
- **Suggestions, not answers.** Save a scene/show on the mixer before you enter any EQ, so you can go back. Always listen for yourself.
- **No warranty.** You use PA Pilot at your own risk. The developer is not liable for damage to equipment, hearing or events.
- **Privacy.** PA Pilot doesn't send measurements or personal data anywhere. The only internet traffic is a check for new versions. The phone remote works only on your local network.

## What you need

| | |
|---|---|
| **A digital mixer with multichannel USB audio** | The USB cable carries the audio. The network cable is only for the mixer's own app. |
| **A measurement microphone** | For example a Behringer ECM8000 (needs 48 V phantom power). A calibration file is optional. |
| **A Windows PC or a Mac** | Your phone can be a remote control while you walk around. |

## Install

**Windows:** unzip, open the `PA Pilot` folder and run `PA Pilot.exe`. The app isn't code-signed yet, so Windows may show *"Windows protected your PC"*. Click **More info → Run anyway**. If your mixer has an ASIO driver from the manufacturer, install it and restart the PC with the mixer connected.

**Mac:** unzip and move `PA Pilot` to Applications. The first time, macOS may say the developer can't be verified. Go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**. Allow microphone access when asked, because that's how macOS names the mixer's audio input.

Not sure about your setup? Start in **test mode**. It uses a simulated room, so you can learn the app without a mixer.

## How the measurement works

PA Pilot plays a sweep out of the mixer and records two things:

1. the **measurement mic** in the room, and
2. a **reference**: the same sweep sent straight back to the computer before it reaches the speakers.

Comparing the two removes the mixer and the computer from the result, so only the speakers and the room are left. It also gives the exact delay.

### Routing (the principle, for any mixer)

1. **Mic in → computer.** Plug the measurement mic into a channel with 48 V on, and send that channel to the computer over USB.
2. **Test signal → PA.** PA Pilot's *Out N* arrives at the mixer as a USB return. Put it on a free channel and send that channel to Main LR, with the fader at 0 dB and no EQ or effects.
3. **Reference → computer.** Send the **direct out** (or USB send) of that same test-signal channel back to the computer. It should show a level even when the Main fader is down.

On the **Level** screen, *Reference* should move as soon as the test signal plays, and *Measurement mic* only when the PA is actually playing.

### Allen & Heath CQ (tested)

- **USB mode:** CONFIG → USB/SD/BT → USB/SD → Stream Mode: **Multitrack**. In stereo mode the computer only gets 2 × 2 channels.
- **Fixed channel mapping:** channel *N* with source **USB** receives USB return *N*, and its direct out goes to the computer's input *N*.
- **Example:** mic on input 1 → choose **In 1** for the mic. Set channel 14's source to USB → choose **Out 14** and **In 14** (reference) in PA Pilot.

### Other mixers (help wanted)

Behringer X32/Wing, Midas M32, Yamaha TF/DM3, Allen & Heath SQ/Qu, PreSonus StudioLive and Soundcraft Ui/Si all have multichannel USB, but **their routing hasn't been tested with PA Pilot yet**. Look for menus called *USB mode*, *Card*, *DAW*, *Multichannel* or *Direct out*. If you get one working, please send the steps, and they'll go in this guide with credit.

## A tuning in five steps

1. **Setup.** Choose the mixer and channels. Optionally load the mic calibration file, and fill in **The PA system** (subs on an aux or on main, point source or line array, preset on or off). It makes the advice more precise.
2. **Level.** Start with the output slider low. Raise it until the mic sits in the marked zone. Aim for a signal-to-noise ratio above 30 dB.
3. **Measure 2–3 places.** Main listening position first, then spread out, but not right next to a speaker or a wall.
4. **Result.** You get an averaged curve with a target, up to 6 PEQ bands (cuts preferred, boosts ≤ +3 dB), an optional 31-band GEQ and plain-language findings. If the whole low end is far too loud, PA Pilot tells you to lower the subs first instead of carving it with EQ.
5. **Enter and check.** Type the EQ into Main LR, then measure once more to confirm.

**Tools:** sub/top delay and polarity, delay speakers, L/R check with voice prompts, and room analysis (reverb time RT60, clarity C50 and speech intelligibility STI). Projects and PDF reports are saved under *Documents/PA Pilot*.

## When something goes wrong

Press **?** in the top right of the app for the most common problems: mixer not showing up, ASIO errors, only 2 × 2 channels, the reference not moving, clipping. At the bottom there is **Copy diagnostics**. Paste that text when you ask for help.
