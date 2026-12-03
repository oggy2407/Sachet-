# Sachet

🔗 **Live Demo:** [sachetbharat.netlify.app](https://sachetbharat.netlify.app/)

**Learn to beware of scams, and what to do when one happens.**

Sachet helps people recognise phone and online scams and know exactly how to respond. A fictional caller shows how real scammers apply pressure (urgency, authority, fear). You see the red flags, find out what you should have done, and leave knowing the safe steps to take in real life.

No sign-up. No real phone calls. No stored data.

![Sachet Lesson Library Shelf]()

---

## The problem

Fraud over calls, messages and links works on pressure, not technology. A fake bank executive or officer creates a deadline, then asks for an OTP, PIN or card details. Most awareness material is a poster or a forwarded warning: people read it, but few know how it feels to be rushed by a confident voice, or what to do next. Sachet shows them both.

---

## What's inside

Two connected experiences:

### Lesson library (`lessons.html`)
- 12 scam lessons on a curved 3D shelf of covers: fake KYC call, never share OTP, no such thing as "digital arrest", too-good job offer, bad links, payment-request trap, screen-share trap, prize fees, parcel on hold, fake customer care, sure-profit scams, and report it fast.
- Each lesson explains how the scam works, its red flags, and **what to do**.
- **TRY** plays a short voice call for that lesson: it rings, you answer, the caller speaks, and you choose how to reply. Give in and you see **YOU GOT SCAMMED** and exactly what you handed over. Refuse, verify or hang up and you see **YOU STAYED SAFE**. Either way you get that lesson's advice.

![Lesson Overview Example](./Screenshot%202026-12-03%20185156.png)

### Practice Simulator
- Experience interactive voice calls simulating scam scenarios directly in the browser to build practical resistance against scam pressure.

![Practice Call Screen]([./Screenshot%202026-12-03%20185215.png](https://github.com/oggy2407/Sachet-/blob/main/photo/caller.png))

---

## What to do if you get a suspicious call or message

These are the steps Sachet teaches in every lesson:

1. **Stop and hang up.** Urgency is the scammer's main tool.
2. **Never share an OTP, PIN, CVV or password.** No bank, officer or company needs it from you on a call.
3. **Check on your own.** Call the number printed on your card, or open the official app yourself. Never use a number or link the caller gives you.
4. **Don't install apps or tap links** because someone asked you to.
5. **Tell someone you trust.** Real officers don't demand secrecy.
6. **If money is lost or a code was shared,** contact your bank at once, call **1930** (National Cyber Crime Helpline) and report at **cybercrime.gov.in**.

---

## How it works

```
Pick a lesson or scenario
        |
 Incoming call rings -> you answer
        |
 Caller speaks (browser voice) -> you reply
        |            (simulator: real-data check runs first)
 Caller pushes harder if you hesitate
        |
 Call ends: you gave in / refused / verified / hung up
        |
 Result and advice: what happened, the red flags, what to do
```

---

## Tech stack

- **Front end:** plain HTML, CSS and vanilla JavaScript, with SVG art. No framework, no build step, no backend.
- **Voice and sound:** the browser's built-in speech synthesis for the caller, and Web Audio for the ringtone and line noise.
- **Hosting:** Netlify ([sachetbharat.netlify.app](https://sachetbharat.netlify.app/)), GitHub Pages, Vercel.

---

## Project structure

```
├── lessons.html        # lesson library with voice call lessons
└── README.md
```

---

## Getting started

### Run locally
Open `lessons.html` in a browser. Or serve the folder:
```bash
python3 -m http.server 8000
```
Then open `http://localhost:8000/lessons.html` or `http://localhost:8000/`.

---

## Privacy and safety by design

- **Fictional only.** The caller never names a real bank, agency, officer, company, number or link. The only real names shown are the official reporting channels (the 1930 helpline and cybercrime.gov.in).
- **Never contacts anyone.** There is no phone-number field. The app never places a call or sends an SMS.
- **Real-data check.** In the simulator, the browser blocks messages that look like real data (13-19 digit numbers, 12-digit Aadhaar-shaped numbers, PAN-shaped strings, 10-digit mobile numbers). Short 4-8 digit codes are allowed as the made-up code.
- **Nothing stored.** There is no server or database. Everything stays in the page's memory and disappears when the tab closes.
- **Always labelled.** The call screen shows a permanent notice that nothing in it is real.

---

## Extending it

- **New simulator scenario:** add an entry to the `SCN` registry in `index.html` and its scripted lines. Only Fake Bank KYC is wired today.
- **New lesson:** add an entry to each of the `LS`, `DS`, `TK` and `TG` arrays in `lessons.html` (title, description, caller lines, and the give-in / safe replies), add its icon, and update `N` (and `TOT`, which is `3 x N`).

---

## Browser support and voice

The caller's voice comes from the visitor's own browser, so how it sounds depends on the device. Edge on Windows usually has the best "Natural" English (India) voices; Chrome, Android and iPhone Safari work well; some Linux setups sound robotic or stay silent. Sound starts only after a tap (TRY, then Answer), as browsers require. Test on the device you will present from.

---

## Roadmap

- More scenarios (digital arrest, job offer, parcel and others) in the simulator.
- Hindi and regional languages across the lesson library.
- Phone-call (IVR) or WhatsApp version for people without smartphones.
- Dashboards for schools, colleges, banks and employers.
- Pre-recorded voices for a consistent sound on every device.
  
---

## Team 
- oggy
