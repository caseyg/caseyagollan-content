---
title: Thinking out loud about Daylight Computer, e-ink, and paper
_micropubContentFormat: markdown
ai-attribution:
  - AIA Eh v1.0
category:
  - e-ink
post-status:
  - published
date: 2026-12-26T10:11:58-05:00
_micropubType: h-entry
syndication:
  - https://bsky.app/profile/caseyagollan.com/post/3n5lfidongfff
  - https://social.coop/@caseyg/117853256160887652
---
Today I opened my "[Daylight Computer](https://daylightcomputer.com/)" (DC1) tablet to test an Android app that I'm working on. And I got a big surprise. A whole new operating system. "Sol:OS". I'll write a bit about the OS soon.

Daylight Computer Co. is a very *slow* company... I looked back at my email and I first pre-ordered the device in March 2024, thinking that it would arrive in time for summer 3 months later. I dreamed of being outside on a screen.

 The device didn't ship until November...8 months later. 

<figure><img src="https://files.caseyagollan.com/publishing/2026/12/f8c5129a-29de-43ce-8faa-d67661023a57.png" alt="daylight-co"><figcaption>Emails over about 3 years from Daylight Computer Co. promising a device and OS "coming soon". (Collage made with the new Sol:OS Notebooks feature.)</figcaption></figure>

And when it did ship, its own "operating system" had not yet been developed, so it used the third-party "[Niagra](https://niagaralauncher.com/)" launcher. Unlike iOS, where the home screen is just *what you get,* on Android (which the Daylight Computer is built on) you can swap out the home and app launching experience. Niagara is a fine piece of software, so it pretty much did the job well enough. A few Daylight-built apps for writing and reading were so half-baked that they were effectively unusable. But that didn't matter much because it supported great apps like Obsidian and Readwise. And not great but otherwise-dominant apps like Kindle.

Two months later, the company teased that its OS would be rolling out in 2025. But there were no substantive releases throughout 2025 or 2026. Rumors circulated on Reddit that the company was insolvent. Though they did continue to send marketing emails promoting general "screen wellness" concepts throughout the year, without any noticeable feature development or product updates.

The biggest thing I hoped for was actually hardware: a keyboard case similar to reMarkable's brilliantly designed and engineered [Type Folio](https://remarkable.com/products/remarkable-2/type-folio).

But I instead settled into the fact that the device would probably never get updated and the company would likely go under. I still liked my DC1 a lot and used it pretty regularly. And because it's a generic Android device, it did continue to improve through community development like [Supermirror](https://supermirror.app/), which basically allows you to sit the tablet on top of your laptop screen as a replacement monitor in bright daylight.

---

The Daylight Computer is often mistaken for an e-ink device but it is not in fact e-ink. It is a [transflective black-and-white liquid crystal display](https://en.wikipedia.org/wiki/Transflective_liquid-crystal_display). Sort of like if you took the color out of a regular computer screen, and gave it a warm orange backlight instead of a "true" (blue-ish) backlight. So it *feels* like "e-paper" in a lot of ways. And it is better in one key way:

DC1 tries to solve a notorious problem with e-ink: lag.

![For anyone who has ever tried to go 100% e-ink, you have probably suffered from REFRESH... Pages can take a long time to refresh and flicker in a way that is a bit jarring, because e-ink is like a gigantic electronic etch-a-sketch. Sidenote: for COLOR e-ink displays this is even longer and weirder, almost like watching a print being made of each layer of color) ((so the effect is actually cool if you don't have anything to accomplish, and just want to think about the process of turning particles into images)). But it's a little impractical if you want to navigate at internet speed, or even real world speed.](https://files.caseyagollan.com/publishing/2026/12/4a1af676-2e1b-4d84-a787-d78012e8ae70.png)

I've used a lot of e-ink devices. Or it's probably more accurate to say that I've *collected* a lot of e-ink devices (because I haven't really ended up using most of them day-to-day). But I remain always hopeful that some new iteration will change my life. 

However I have yet to encounter a device that really handles lag or refresh well.

Probably the most widely adopted e-ink device is Amazon's Kindle. They've done some really good engineering to make page refreshes much faster and more natural over the years. At this point, it's unnoticeable for regular page turning. But if you have ever wanted to flip through a book, or move back and forth between sections, it becomes a little excruciating...missing swipes, and just not keeping up:

<figure><img src="https://files.caseyagollan.com/publishing/2026/12/566417b2-efe9-4952-bb88-5c3d0138230e.mov" alt="kindle"><figcaption>Navigating "The Complete Haiku of Basho" on Kindle Paperwhite (12th Generation)</figcaption></figure>

There was some ingenuity put into building a bottom "scrubber" but given the hardware limitations it still doesn't really work very well. And even the "contact sheet" grid is slow to load and scroll.

On a linear book this is maybe not so important. But once you introduce writing and web researching, it becomes basically a problem.

The best designed and engineered e-ink tablet for writing that I've used is the reMarkable tablet. Despite its solid and considered design, it suffers from a similar lag and refresh problem as the Kindle (and other e-ink).

One elegant solution is hyperlinks, and a planner called [Hyperpaper](https://hyperpaper.me/) which makes extensive use of hyperlinks! The idea is that instead of just relying on linear swiping or other lag-ridden generic-UI for navigating documents, each Hyperplanner page contains contextually relevant links that allow you to get to any nearby day, week, month, or tracker in one tap.

<figure><img src="https://files.caseyagollan.com/publishing/2026/12/521e15e3-81fd-4741-9809-5e6116dde8a1.mov" alt="hyperpaper"><figcaption>Hyperpaper Planner on reMarkable 2</figcaption></figure>

I used this in 2025 and for a tiny bit of 2026. But eventually it was just too slow and unreliable. Waiting for a device startup loading bar to finish. Opening the document that forgot its place. Forgetting to charge the device. etc. etc. It alllllmost worked well enough. But at the end of the day: e-ink actually made planning *more* cumbersome than just carrying a paper bullet journal and another tiny paper flip book for fleeting thoughts.

Here is the same book of poems shown in the first video, running on the Daylight Computer:

<figure><img src="https://files.caseyagollan.com/publishing/2026/12/cc25db69-3c6a-4937-bbd7-90a3596b7b92.mp4" alt="dc1"><figcaption>Navigating "The Complete Haiku of Basho" in the Kindle app on Daylight Computer (DC1). Video from Bitcam.</figcaption></figure>

Some taps are missed. The swipes are instant. Scrubbing is a lot faster. But the app is still just kind of *off*. For example, I tried a pinch gesture not remembering that Kindle takes that to mean: increase the text size in very clunky steps, instead of "zoom smoothly, following my fingers".

So on a more highly responsive device like the DC1, a new bottleneck emerges: crappy software. Fully supporting [direct manipulation](https://en.wikipedia.org/wiki/Direct_manipulation_interface) turns out to be critical in order to create an experience that feels intuitive instead of disjointed. Even if the hardware can technically pull it off, the lack of integrated software makes the DC1 almost as clunky as e-ink for important interactions.

Here's the same book on paper. I took all the videos through the [BitCam](https://bitcam-app.com/) app because it sort of helps me see at a higher level by enforcing a shared level of lossiness.

![book](https://files.caseyagollan.com/publishing/2026/12/6ac0a913-2c45-4d00-a634-92b0226dae0a.mp4)

A silly takeaway: Across these devices there is no better way to read a book than...a book. Or make a plan than...a planner. So what is e-ink good for?

Software can do things that paper can't do. Managing highlights is a big one. Searching a text! These are cool.

But most of this media (except the Hyperplanner!) and its readers aren’t really taking advantage of a computer’s adfordances  very intentionally. Instead books on screens end up mimicking paper in a way that holds no comparison and is just pretty dissatisfying!

DC1's new software (which we haven't looked at yet) still doesn't fix this entirely. Notably for the core job of reading: it still falls back onto the (sorta crappy!) Kindle Android app, even dedicating a physical button to opening the Kindle app. Probably because.tktktkSo it's a mixed bag. But Sol:OS is implementing some really cool and uncommon ideas around notes as a layer (rad) and AI as an overlay (controversial), which I'll share in another post soon.