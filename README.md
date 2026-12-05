# PA Pilot (beta)

**Tune your PA through your digital mixer.** Measure from 2–3 places in the room and get concrete EQ you can type straight into the mixer. It's free, and it runs on Windows and Mac.

➡️ **Download:** [latest release](../../releases)  ·  **Guide:** [Getting started](docs/GETTING_STARTED.md)  ·  **Testers:** [Beta notes](docs/BETA.md)

> **Beta.** PA Pilot is made by a volunteer sound engineer with help from AI. So far it has only been tested thoroughly with an Allen & Heath CQ-20B.
> **The test signal can be very loud:** start low, wear hearing protection and keep your limiters on. The EQ is a suggestion, not the answer: save a scene first and trust your ears. There is no warranty; see the [licence](LICENSE.txt).

## What it does

- Uses your **digital mixer as the USB audio interface**. You only need a measurement mic.
- Measures **2–3 positions**, averages them and compares the result to a target curve.
- Suggests up to **6 PEQ bands** (mostly cuts, boosts ≤ +3 dB) or a **31-band GEQ** for Main LR.
- Explains the result in plain language. For example, if the whole low end is far too loud, it tells you to lower the subs first.
- Includes sub/top delay and polarity, delay speakers, an L/R check, room analysis (RT60, C50, STI), a phone remote and PDF reports.
- Comes in English and Norwegian, with a test mode so you can try it without a mixer.

## Feedback and bugs

Please use **[Issues](../../issues/new/choose)**:

- **Bug report:** something doesn't work. Paste the diagnostics from **? → Copy diagnostics**.
- **Mixer routing:** you got PA Pilot working on a mixer that isn't in the guide yet. Your steps will help others.

The source code isn't public during the beta. This repository holds the downloads, the guides and the feedback.
