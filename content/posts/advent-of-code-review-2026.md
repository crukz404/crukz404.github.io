+++
date = '2026-12-23T10:30:00+10:30'
draft = false
title = 'Advent of Code Review 2026'
disableShare = true
tags = ['code review', 'web']
+++
I've been interested in the Code Review badge that [PentesterLab](https://pentesterlab.com) offers for a while now, but with my BSCP studies taking up a lot of my spare time, I'd put it on the back burner until I had the capacity to commit myself to it properly. But, when I got an email about the 2026 Advent of Code Review, my interest was sparked. I've always had a soft spot for daily challenges, racking up triple digit streaks on Wordle, Duolingo and Chess.com, so commiting myself to 5-10 minutes per day felt like a no-brainer.

I'm by no means a programmer, I can write HTML/CSS/JavaScript and some sloppy Python, but I learnt all my of web development skills before I got into CyberSec. This was my first proper go at some code review and I found it quite daunting at first. I quickly found that the process of analysing code and applying critical thinking into how it could be exploited was exhilarating. I found myself coming back day-after-day to do the next challenge and surprisingly, solving all but two challenges. 

![A screen shot with my progress on the 2026 advent of code, solving all but two challenges.](/assets/img/advent-of-code-2026.png)

I found myself thinking about code review more and more as the month went on, was this my next obsession in OffSec/AppSec? As someone who loves web app hacking and JavaScript, it felt like the natural progression. I was lucky enough that a kind stranger (thank you, 4k41) gifted me 2 months of Pro membership to the platform, meaning I have access to all the Pentester Lab content and can continue my learning for a while longer. Now I just need to decide whether to take a detour from my BSCP studies, or only use it when I need a break from trying to wrap my head around HTTP request smuggling..

I'm not sure if the challenges are still live after the 24th of December but you can find them [here](https://pentesterlab.com/advent), if you're interested.

Here is an example of the challenge from 23/12/2026, which is written in TypeScript:
~~~TS
const LOCALHOST = "127.0.0.1";
function shouldVerifyTls(rawUrl: string): boolean {
  const url = new URL(rawUrl);
  const isLocalhost = url.host.startsWith(LOCALHOST);
accepted
  return url.protocol === "https:" && !isLocalhost;
accepted
}
~~~

The goal is to make a non-loopback host skip certificate checks, can you spot the line(s) of vulnerable code?

If the challenges are still available, I highly recommend you have a go, hopefully you'll enjoy it as much as I did.

`>_crukz`