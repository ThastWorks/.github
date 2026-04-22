<!-- Thåst Works — GitHub organisation profile -->
<!-- Deploy to: github.com/ThastWorks/.github/profile/README.md -->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/thast-works-logo-square-light.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/thast-works-logo-square-dark.png">
    <img src="./assets/thast-works-logo-square.png" alt="Thåst Works" width="200" height="200">
  </picture>
</p>

<h1 align="center">Thåst Works</h1>

<p align="center">
  <em>Live Television &amp; Outside Broadcast</em>
</p>

<p align="center">
  <a href="https://thast.works">thast.works</a>
  &nbsp;·&nbsp;
  <a href="mailto:works@thast.works">works@thast.works</a>
  &nbsp;·&nbsp;
  <a href="tel:+46700303060">+46&nbsp;700&nbsp;30&nbsp;30&nbsp;60</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/based_in-Bor%C3%A5s-000?style=for-the-badge" alt="Based in Borås">
  <img src="https://img.shields.io/badge/working_across-continents-000?style=for-the-badge" alt="Working across continents">
  <img src="https://img.shields.io/badge/register-en--GB%20%7C%20sv--SE-000?style=for-the-badge" alt="Language register en-GB / sv-SE">
</p>

---

> Live television &amp; outside broadcast. Editorially, artistically, technically. Every second is craft. Based in Borås, working across continents.

---

## About

Thåst Works is a broadcast production collective. We build content and structure for live television, studio and outside broadcast — from first sketch to final frame. Editorially, artistically, technically. A television production is always a craft under time pressure, and we carry the responsibility for the signal, for the story, for the people behind and in front of the camera.

Most of what we do lives in trucks, control rooms and OB compounds and never makes it to a public repository. What you will find here is the tooling we build to keep those productions honest: protocol glue, timing auditors, playout helpers, signal instrumentation, and the occasional experiment we couldn't *not* open-source.

## Capability clusters

| Cluster | What it looks like on air |
|---|---|
| **Engineer in Charge (EIC)** | Technical leadership of the live production — from patching to playout to post-show wrap. |
| **Vision engineering** | Camera shading, colour science, signal discipline across every SDI and IP path. |
| **OB technical coordination** | End-to-end responsibility for the outside broadcast chain: trucks, comms, feeds, transmission. |
| **Esports broadcast production** | Tournament-scale live TV for the games industry — international distribution, multi-language feeds, very large audiences. |
| **Broadcast tooling** | The code in this org. Open where we can, instrumented where we can't. |

## How we build

We write software for environments where there is no second chance. That shapes every decision below.

### Do

- **Ship deterministic behaviour.** Same input, same output, every take.
- **Design the failure mode first.** Every signal path has a documented rollback.
- **Measure, don't guess.** Loudness to EBU&nbsp;R128. Timing to PTP. Peaks to true peak. The meter is the authority.
- **Document like the rollback depends on it.** Because it does.
- **Keep a one-pager in the truck.** A paper printout is a redundancy layer.
- **Write in British English.** Dates in ISO&nbsp;8601. Units in SI. Loudness in LUFS.
- **Instrument everything.** If it didn't emit a log line with a timecode, it didn't happen.

### Don't

- **Prefer clever over correct.** Broadcast hates clever. We choose the boring, battle-tested path almost every time.
- **Mock the hardware.** Mocked tests pass; racks fail.
- **Over-automate.** We do not automate a workflow we haven't first rehearsed by hand.
- **Ship silent failures.** A log line that hides is a bug we haven't found yet.
- **Patch around a failing converter.** Replace the part. Move on.
- **Treat `-6 dBFS` as a loudness target.** That is not what R128 means.
- **Deploy on a Friday.** If it cannot wait until Monday, it cannot wait until rehearsal.

## The stack we trust

Selected building blocks. Not exhaustive — just the ones we reach for without thinking.

![TypeScript](https://img.shields.io/badge/-TypeScript-000?style=flat-square)
![Node.js](https://img.shields.io/badge/-Node.js-000?style=flat-square)
![Python](https://img.shields.io/badge/-Python-000?style=flat-square)
![Web Audio API](https://img.shields.io/badge/-Web_Audio_API-000?style=flat-square)
![Canvas & WebGL](https://img.shields.io/badge/-Canvas_%26_WebGL-000?style=flat-square)
![CasparCG](https://img.shields.io/badge/-CasparCG-000?style=flat-square)
![AMCP](https://img.shields.io/badge/-AMCP-000?style=flat-square)
![OSC](https://img.shields.io/badge/-OSC-000?style=flat-square)
![Ember+](https://img.shields.io/badge/-Ember%2B-000?style=flat-square)
![TSL/UMD](https://img.shields.io/badge/-TSL%2FUMD-000?style=flat-square)
![MOS](https://img.shields.io/badge/-MOS-000?style=flat-square)
![SRT](https://img.shields.io/badge/-SRT-000?style=flat-square)
![NDI](https://img.shields.io/badge/-NDI-000?style=flat-square)
![ST 2110](https://img.shields.io/badge/-ST_2110-000?style=flat-square)
![PTP & NTP](https://img.shields.io/badge/-PTP_%26_NTP-000?style=flat-square)
![EBU R128](https://img.shields.io/badge/-EBU_R128-000?style=flat-square)
![Cloudflare](https://img.shields.io/badge/-Cloudflare-000?style=flat-square)

## Notes from the field

> [!NOTE]
> A live production is a choreography of small promises — to the viewer, to the anchor, to the cue card that said "30 seconds." Every frame that leaves the truck is a promise kept.

> [!TIP]
> The most useful broadcast tool you will ever write is the one that prints a timecode next to every state change. Every other feature is an optimisation.

> [!IMPORTANT]
> Redundant signal paths are not a luxury. They are the definition of *live*.

## Working with us

<details>
<summary><strong>What to send in a first email</strong></summary>

- Dates, venue, and whether the signal is SDI, IP (ST&nbsp;2110 / NDI / SRT), or a mix
- The chain in one paragraph: source → switch → playout → encode → distribution
- The failure mode you are most worried about
- Known unknowns

We reply faster to specific problems than to open-ended enquiries. A one-line brief beats a ten-slide deck.

</details>

<details>
<summary><strong>How we engage</strong></summary>

- **On-site roles:** EIC, Vision Engineer, Technical Coordinator, OB Supervisor
- **Remote roles:** REMI workflows, signal instrumentation, automation authoring
- **Tooling:** bespoke broadcast software, open-sourced where useful
- **Advisory:** rundown review, loudness audits, timing audits, post-mortems

</details>

<details>
<summary><strong>Languages and time zones</strong></summary>

- Working languages: British English, Swedish
- Primary time zone: Europe/Stockholm (CET/CEST)
- Willing to run on CT, ET and APAC rotations when the production demands it

</details>

## Find us

| Surface | Link |
|---|---|
| Website | [thast.works][website] |
| Email | [works@thast.works][email] |
| Phone | [+46&nbsp;700&nbsp;30&nbsp;30&nbsp;60][phone] |
| Founder | [David Thåst][founder] · [Wikidata Q138853419][wikidata] |
| Personal GitHub | [@FiLORUX][filorux] |

---

<p align="center">
  <sub>Thåst Works · Borås, Sweden · Live to air. Live to tape. Live to the second.</sub>
</p>

<p align="center">
  <sub><em>Every second is craft.</em></sub>
</p>

[website]: https://thast.works
[email]: mailto:works@thast.works
[phone]: tel:+46700303060
[founder]: https://thast.works
[wikidata]: https://www.wikidata.org/wiki/Q138853419
[filorux]: https://github.com/FiLORUX
