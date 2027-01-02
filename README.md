# RotateGH

A watch face for the **Xiaomi Smart Band 10 and 11**. Minutes and seconds are
printed on two rings that turn, like the dials of an old instrument: the
seconds ring clicks forward once a second.

<p align="center">
  <img src="docs/images/face-and-aod.png" width="640" alt="The watch face by day and by night, and its always-on display">
</p>
<p align="center"><em>By day, by night, and the always-on display.</em></p>

**Download:** the ready-to-install `.bin` is in [Releases](../../releases).

## What it shows

- hours, minutes and seconds (24-hour clock)
- weekday and day of the month, **in English or Italian**
- weather and temperature (°C), with an orange sun by day and a yellow moon at
  night
- sunrise and sunset, with an arc that follows the part of the day
- vitality points earned today (upper arc, full at 20)
- steps, calories or active minutes: you choose (lower arc)
- heart rate (last reading), next alarm, battery
- a crossed-out Bluetooth symbol, above the hours, when the phone is not
  connected

The always-on display keeps only hours, minutes and date.

## Settings (complications)

A complication is a part of the face whose content you pick on the band.
**Press and hold the watch face, then tap the gear.** There are two:

| Part of the face | Choices |
|---|---|
| Weekday | **Italian** (as installed), **English** |
| Lower arc | **Steps** (as installed), **Calories**, **Activity** (active minutes) |

> **English weekday:** the face is installed with the Italian one
> (LUN, MAR, MER...). Choose *English* in the settings to get MON, TUE, WED...
>
> **Always-on display:** on the Band 11 it follows your choice. On the Band 10
> it keeps the Italian weekday even when you choose English: this seems to be
> a limit of the software of that band, not a setting you missed.
>
> To have English there too, or any other language, change the pictures and
> compile the face again with
> [Pills Maker](https://github.com/alan0ford/pills-maker): replace the seven
> files in `images/giorni` (`0.png` = Sunday ... `6.png` = Saturday, 52×30
> pixels) with those in `images/giorni_en`, or with your own.

The lower arc shows how close you are to your daily goal; the number next to
it is the actual value.

<p align="center">
  <img src="docs/images/lower-arc.png" width="560" alt="The three choices of the lower arc: steps, calories, active minutes">
</p>

## Touch areas (jumps)

Tap these parts of the face to open an app of the band:

<img src="docs/images/touch-areas.png" width="260" align="right" alt="Map of the touch areas, numbered from 1 to 8">

| No. | Tap | Opens |
|---|---|---|
| 1 | weather icon | Weather |
| 2 | upper arc | Vitality |
| 3 | empty space above the hours | To-do |
| 4 | hours | Alarm |
| 5 | minutes | Countdown |
| 6 | date | Calendar |
| 7 | lower arc, its icon or its number | Steps |
| 8 | heart and heart rate number | Heart rate |

Number 7 is four areas that open the same app: they follow the curve of the
arc. It opens Steps also when the arc shows calories or active minutes.

<br clear="both">

## Installing

1. Download `RotateGH_pills.bin` from [Releases](../../releases).
2. Send it to the band with
   [PillsTransfer](https://github.com/alan0ford/PillsTransfer), a free Android
   app: its page explains how.

Mi Fitness lists the face without a preview: that is normal for watch faces
that are not in the Xiaomi catalogue.

## The project

The files here are the complete project, made with
[Pills Maker](https://github.com/alan0ford/pills-maker), a free editor and
compiler for these bands. Open this folder in Pills Maker to see how the face
is built.

## Sharing

You are welcome to use it, study it and change it for yourself. If you share
it, or a version of your own, please name the author (alan0ford) and link this
page. **Please do not upload it to watch face apps or sites that earn money
from ads or subscriptions.**

If you like it, a star or a thank you is always appreciated.

## Licence and credits

Design and original pictures: © 2026 alan0ford,
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
The idea of the turning rings comes from other watch faces; the rings here were
drawn from scratch.

The other parts keep their own licences (details in
[CREDITS.txt](CREDITS.txt)):

- icons based on **Material Symbols** by Google, modified (Apache 2.0)
- date in **Saira** (SIL Open Font License 1.1)
- this watch face uses the **MiSans** font by Xiaomi

## Disclaimer

A hobby project, not affiliated with or endorsed by Xiaomi or Google. Tested
on a Smart Band 10 and a Smart Band 11. **Use it at your own risk**, without
any warranty: a faulty watch face can make a band restart or hang, and a
factory reset may be needed.
