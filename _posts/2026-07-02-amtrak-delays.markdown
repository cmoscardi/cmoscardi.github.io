---
layout: post
title:  "How bad is Amtrak's annual summer meltdown?"
subtitle: ""
date: 2026-07-02 13:20:00
categories: blog
---


I have been traveling up and down Amtrak's Northeast Corridor for most of my conscious life. Whether braving [blizzards](https://en.wikipedia.org/wiki/North_American_blizzard_of_2003) (age 11), [bomb scares](https://www.npr.org/2016/09/19/494538444/after-weekend-blast-theres-a-bigger-police-presence-in-new-york-city) (age 25), or any number of personal ups-and-downs, the Amtrak has always gotten me there. After spending enough time on NEC trains in the summer, one comes to learn that, in addition to melting your ice cream, extreme heat wreaks havoc America's aging rail infrastructure. ([Here's a video](https://www.youtube.com/watch?v=A2QnTf58zQM&t=22s) for the curious).

I'm not sure what triggered this curiosity, but for the first time yesterday, I started to wonder: how bad does it get? Just how delayed will I end up being on a hot summer's day?

## Anecdata: the train I just took
Yesterday (July 1, 2026), I took Amtrak's 131 Northeast Regional train from New York to Baltimore. Yesterday's average temperature along the NEC was something like 88 degrees, with highs of 95 at 3pm. It left New York Penn Station on-time, at 12:10pm. This was a somewhat strategic train choice on my part, as I am well aware that the real service meltdown comes in the afternoon, when the afternoon sun is at its peak. However, with a scheduled arrival into Baltimore right around 3pm, I had an inkling that I wouldn't get through this trip scot-free. That turned out to be true -- I arrived in Baltimore about 30 minutes late. As we proceeded down the corridor, I noticed the train having to slow to a crawl in unusual places, likely due to the speed restrictions in place on hot days like yesterday. By 3pm, Amtrak had shut down one of the tracks outside Baltimore. This meant that trains in both directions had to "single track" (i.e. wait for each other to pass through, like a one-lane bridge). While my train got lucky and was allowed to proceed without waiting for too long, you can imagine how this introduces substantial delays and dramatically reduces the number of trains that can run in a day.

What I didn't know at the time was that I _narrowly_ avoided a far worse travel day with this train. At these temperatures, there is something like a 1 in 3 chance that my train would have been outright cancelled. If that had happened, I would have had to cram onto a later train, or try again the next day (which, in a heatwave, would have been just as much a roll of the dice).


## The real data: the train I just took
When I started trying to quantify the relationship between Amtrak delays and temperature, I'd assumed I would mostly be figuring out _how long_ my delay would be. That proved to be completely false. Before even investigating more granular on-time performance data, it is possible to surmise from [news articles](https://kfiam640.iheart.com/content/2026-07-02-amtrak-cancels-multiple-northeast-trains-due-to-heat/) that the real risk is train cancellation. Amtrak simply can't run as many trains up and down the corridor during heat waves, and there's a good chance your trian will get cancelled. After a bit of research through these news articles, I realized I'd need to look at cancellation likelihood as well as overall delay times, for the trains that end up running.

I used one comprehensive data source to look at Amtrak's on-time performance and cancellation history: Cristopher Juckins' absolutely brilliant [Amtrak Status Maps Archive Database](https://juckins.net) (ASMAD). If you are anything like me, you probably feel a spiritual affinity to this work, and I'm so glad that Christopher runs this archive. (It is also a great resource if you're curious about a route's on-time performance in general, which can be especially helpful outside the NEC where Amtrak doesn't own the track).

The first data I pulled was the entire status history of the 131 train for the past 6.5 years, from 1/1/2020 til 07/02/2026. From there, the first plot I made showed the likelihood of cancellation vs. daily average temperature.

![plot](/static/images/amtrak/cancellations_131.png)

The left side of the plot is interesting, too. Much like life on planet earth, Amtrak, or at least the 131 train, seems to have a "goldilocks zone" of temperature wherein it will not be cancelled. Too cold, and you are in for a rough day of travel. The same goes if it's too hot.

After seeing this data (and saving the exact outfit I was wearing for the next time I have to roll the dice with a train that's reasonably likely to get canceled), I quickly plotted out how delayed the 131 trains that ran on hot days ended up being.

![plot](/static/images/amtrak/scatter_131.png)

You can visually tell that after about 85 degrees, your probability of delay goes up substantially. Let's quantify that in a graph.

![plot](/static/images/amtrak/delays_131.png)

Soo.. yeah. Above 85 at noon, and you're fucked, at least on the 131. This makes sense intuitively given that your cancellation likelihood increases so much at 90 degrees... by 3pm, it's probably 90 degrees, and you've probably had to slow down somewhere along the way. Interestingly, your base likelihood of being delayed by > 5 mins (even in the goldilocks zone) is about 1 in 3. Perhaps Amtrak should make like the airlines and pad their schedules a bit.


## The real data: more trains
