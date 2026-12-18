---
title: "Free roaming for 20 months: Current consulting updates"
date:
  created: 2026-12-17
  updated: 2026-12-17
draft: true
categories: 
    - personal
authors:
  - kim
comments: false
links:
  - One year of Freelancing: https://www.mcguirerobotics.com/blog/2026/05/07/one-year-of-freelancing-i-guess-were-doing-this-for-real-now/
  - Six Months Down The Freelancing Road: https://www.mcguirerobotics.com/blog/2025/10/12/six-months-down-the-freelancing-road/
  - Flying Solo - the Start of my Robotics Freelancing career: https://www.mcguirerobotics.com/blog/2025/04/10/flying-solo/
---

<script data-goatcounter="https://knmcguire.goatcounter.com/count"
async src="//gc.zgo.at/count.js"></script>

<!-- TODO KIM: new picture. Save it as images/freelancing_20months.png, or change the name here and below -->
[![](images/freelancing_20months.png){width=100}](freelancing_1year_8months.md)


_20 months of freelancing, and no, I still don't have it all figured out! In this post, I'm sharing how the robot challenge went, why I really need to stop getting excited about projects that aren't signed yet, and how I ended up trying to get Windows onto the ROS buildfarm (yes, really!). Spoiler: my cats have a new office mate..._


<!-- more -->
![image](images/freelancing_20months.png){width=500 .center}
*<p style="text-align: center;">TODO KIM: new caption</p>*

## Seems like I've done a lot?

It's been a year and a half (and a few months) since I started freelancing, and almost a year since I started my limited company for contracting. So you would say things are running smooth as butter and I have assignments on speed dial. Sad to disappoint you, but no, that is not exactly the case. However, I feel that I've learned so much more now than I had before, and progress is better than the end goal! Especially if it's not clear yet what that end goal is, and to be frank, with the volatile state that Robotics is in right now, sorry I mean, Physical AI, it's just unclear where the field will end up!

At least I have finalized a couple of projects, and I now have a couple of clients I can refer to if people ask 'does Kim actually do great work?', which is nice to have! I'm also still amazed by the great variety of work I've done, from drones, to underwater robots, to manipulators, and now I am doing open source CI work! And I'm also learning the trade of taming coding agents to do my bidding and not ruin my PC (or the code base) in the process. However, there were also some hard lessons to learn, like not getting overly excited about projects that haven't been signed.

## What happened with the challenge?

Of course I had great fun with the project where I joined team [b-robotized](https://en.b-robotized.com/) for the [AI for Industry Challenge](https://www.intrinsic.ai/events/ai-for-industry-challenge). Unfortunately, with challenges, once you are out of the race, that's the end of the project, and that is also what happened. We made it through the qualification and into the first official round, but in early August we found out that sadly we didn't make it to the final one. It was a great project where we could learn a lot, but it was quite intense as well, so much so that I kind of over-relied on other 'soon to be continued' projects.

In May I said to ask me again about manipulator assignments once the challenge was over. So, would I do it again? Yes, I'm definitely open for more manipulator work! And next time I would love to use [MuJoCo](https://mujoco.org/) for it, which we didn't do for this challenge.

## It's not a project until it's signed

So sadly, I learned one of the main lessons of freelancing the hard way, namely, to not reserve your time for a project until the contract has been signed. In the last 20 months, a few (potential) projects fell through, just at the moment that you present or are in the final negotiations of the project. With the first ones, the rejections felt hard, especially when potential clients ghost you without a clear reason. Not that it gets any easier, especially when you have already imagined the entire project in front of you, but perhaps you get over it quicker? But knowing all of this, I still managed to have a couple of really slow months that could have been a little bit more filled with projects.

So what do I do differently now? I always try to keep multiple lines in the water, and I don't save myself anymore for a project that hasn't committed to me yet either. I also try to get from the initial proposal to the actual planning as soon as possible. Feelings will still get hurt, but there are always other possibilities to get excited about (like Windows on the buildfarm!).

## Travel and meetups

So after a quiet August, I just did other things in the meantime to keep myself busy. September started with not one but two ROS meetups here in Sweden! The [first one was in Stockholm](https://discourse.openrobotics.org/t/ros-meet-up-stockholm-nordic-tech-week-september-8th/57373), which I organized together with Scailabs during [Nordic Tech Week](https://www.nordictechweek.org/). This was at [MagasinX](https://www.magasinx.com/), a new and upcoming hub that gives robotics companies a space to develop and, most importantly, to test. A week later we had [the second one in Malmö](https://discourse.openrobotics.org/t/2nd-ros-meetup-malmo-sweden-autonomy-september-15th/57579), right after the [Autonomy conference](https://www.autonomyconf.com/) organized by the Malmö-based robotics company [Staer](https://staer.ai/), with presentations by them and [Power Stow](https://powerstow.com/).

Then off to [ROSCon Global](https://roscon.ros.org/) in Toronto, where I was in the program committee as well. It's my favorite conference of the year, where I get to meet all of the lovely people of the open robotics community. We managed to get together a super impromptu robots and karaoke side-event, and it was an absolute blast to end the conference singing our hearts out! Afterwards, I joined the [Open Source Summit](https://events.linuxfoundation.org/open-source-summit-europe/) in the nice city of Prague (first time for me!), which now also hosted the [PX4 Developer Summit](https://osselceu2026.sched.com/list/descriptions/type/PX4+Dev+Summit), so 2 flies in one go! Always great to see my friends at [Dronecode](https://dronecode.org/).

So still a few more events than usual (yes, I know, I said I'd be stricter with travel...), but I didn't give any conference talks this time and only focused on networking. With projects running low, it was the great opportunity to just tell people out loud that I was looking for new work, and it worked!

## Current projects

So happy to say that I've been super busy in the last couple of months, because I get to do some work in collaboration with [Honu Robotics](https://honurobotics.com/)! One project is surrounding maritime robotics, and one project is for the [ROS buildfarm](https://github.com/ros-infrastructure/ros_buildfarm). For ages there has been the goal to have the ROS buildfarm be able to run Windows, and now we actually have the chance to do so due to the wonder project called [Pixi](https://pixi.sh/latest/).

I'm particularly excited about this project because it allows me to work in the open with open source and help out! Of course I have dedicated myself to spend at least a day a week on open source (and I have been able to do more than that in the less busy months), but such a big project is quite difficult to just do on the side, so it needs dedicated time. Now I don't have to feel guilty about missing a good part of my income, and it allows me to really get into the itty bitty gritty details of the buildfarm and become a more full-fledged part of infra.

This project also allows me to really do things properly in terms of agentic coding. Dealing with something as important as the ROS buildfarm infrastructure, I can't just simply go by with 'Hi! Please put windows on the buildfarm, make no mistakes please thank you!', because that is guaranteed to be a bad time. I spent 3 weeks on prototyping, reading up, making a plan and harnessing up my coding agents. Because according to the [OSRF policy on AI use](https://osralliance.org/osrf-policy-on-the-use-of-generative-tools-in-contributions/), I need to understand every edit the agent makes and see if it is sensible.

I'm planning to write a couple of separate blog posts about getting Windows on the buildfarm, so more on that later!

## So... what about the content?

Yes, I haven't forgotten the tip by the wise bald man mentioned in my [previous blog post](freelancing_1year.md), and yes, that is something that I could have done in my downtime. I have tried to make a more intricate video (like about the AI for Industry Challenge), but with all the traveling that was pretty difficult to do! So for now this blog post is all I have time for, sadly.

And there is also the question of what you do it for. Content is a way to get customers or people interested in your work, but work I've done a year ago still generates some interest today, so it's more about the effort you put in than about how often you post. My [ROS 2 on Windows post](windows_with_robotics.md) is what got me into the ROS infrastructure team in the first place, and look what I'm working on now!

Also, my secret agenda was to see if this could become a second flow of income, so I could dedicate all of my time to open source. Now that I have new clients, and a project where I can spend billable hours on open source work, a part of that goal has already been met... so I need to rethink the reason why I want to reach out. Not completely sure yet, but stay tuned.

## Organizational changes

So the great thing about having your own company is that you are so much more aware of what goes on with running a business. Since I have a limited company, this means that it pays me a salary. I had a grant for half a year where that was compensated for (which was nice to build up a buffer), but from August I could pay myself! It's not a high salary for sure, much lower than what I used to earn, but plenty to cover my personal bills and upkeep at home. But man... there goes a lot on behind the scenes of salary handling. You wouldn't believe how much tax, pension and social contributions are dropped from the initial amount before it hits your personal bank account. And that nice little buffer I had built up evaporated very quickly with just a little time of unbilled work. Quite daunting actually, and I'm happy that I can now start building that up again.

Sadly, it also meant that I now have to say goodbye to my nice workspace at the [Game Habitat DevHub](https://gamehabitat.se/devhub). I was looking for a bigger office for a project that (you guessed it) didn't go through, and I had already canceled my desk ahead of time. So now I'm back to a home office instead. I was looking at sharing an office with others before, but with the little buffer I had and the extra administrative burden, it simply wasn't the time. So my cats just have to deal with having a little bit more of me around.

Still, it would be awesome to have a space to do more robotics hardware... so it is something to aim towards for the future.

## Robotics in Sweden

But maybe that space can be found elsewhere! My meetup in Stockholm got me in contact with some robotics companies there, and it was clear that there is a very active community. But around Malmö things are brewing as well! Just this month, a big grant was awarded to start up a [national robotics cluster](https://iucsyd.se/excellenssatsningen-robotikkluster-i-sverige-mojliggor-inkubator-och-testbadd-hos-iuc-syd-i-malmo/), and the plan is to have a robotics test bed and incubator right here in Malmö! The funding for that part still needs to be applied for, so fingers crossed.

So let's see what it brings! Can there be a shared space where we can conduct our experiments? Perhaps interact with the university here, or organize hackathons/meetups, or perhaps in the future organize a regional ROSCon? I'll keep my eyes open! It would be nice to have the robotics community flourish right around the corner.

## So, how is that enterprise called "myself" doing?

In May I ended with "let's see how I am able to manage this enterprise called myself". Well... it survived a couple of slow months, it lost an office, and it ended up with exactly the kind of open source work I was hoping for. I'll take that!

So for 2027 I'm keeping the plan simple: build that buffer back up, get Windows running on the buildfarm (and write about it!), and not clear my calendar for anything that doesn't have a signature on it. And perhaps I'll finally finish a video, but no promises there :sweat_smile:.

And if you have a robotics project in mind, [feel free to reach out](/)! I promise to only get excited once the contract is signed :wink:.