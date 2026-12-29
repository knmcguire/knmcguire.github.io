---
title: "Windows on the buildfarm"
date:
  created: 2026-12-28
  updated: 2026-12-28
draft: true
categories: 
    - robotics
authors:
  - kim
comments: false
links:
  - Going through the AI for Industry Challenge: https://www.mcguirerobotics.com/blog/2026/09/01/going-through-the-ai-for-industry-challenge/
---

<script data-goatcounter="https://knmcguire.goatcounter.com/count"
async src="//gc.zgo.at/count.js"></script>

<!-- TODO KIM: new picture. Save it as images/freelancing_20months.png, or change the name here and below -->
[![](images/freelancing_20months.png){width=100}](freelancing_1year_8months.md)


_ _


<!-- more -->

![image](images/windowsonbuildfarm.png){width=500 .center}
*<p style="text-align: center;">TBD</p>*

## Publishing the package

So before we continue, you might need a bit of background information about the OSRF's buildfarm, in particular for ROS packages. Many of you that have worked with ROS has very likely started an Github repository with the ROS package and maintaince that, and for most cases that is fine. However, the larger your project grows, and more importantly, the more people that start using your work, then you might want to think about taking an more official step, namely setting up CI and packaging your ROS program. 

## The ROS buildfarm

Ofcourse you can take that all upon yourself, using github action runners or your own, however there is a whole team and infrastructure that can do this all for you! enter, the ROS buildfarm! If you'd like to do the easy apt install: 

```
sudo apt install ros-lyrical-my-ros2-driver
```

So the user does not need to do any building of the package itself, and moreover, no setting up the exact dependencies in your environment as that already comes prepackaged. More over, and perhaps not as much used as we'd like to see, is that once you have a package available, it will also provide CI for you for free on the buildfarm, which can catch regressions for you. This means that every time you have an PR on your repository or the main branch updates, it will automatically run all of the checks for you as well. 

How to release a package you can see that all in this link: https://docs.ros.org/en/rolling/How-To-Guides/Releasing/Releasing-a-Package.html, and if you'd like to s ee the status you can see it here: https://repo.ros2.org/status_page/ros_rolling_default.html.

Here is also a nice list of presentations that explain more about the buildfarm as well:

* ROSCon 2022 Kyoto: https://vimeo.com/showcase/9954564?video=767169376

* ROSCon 2025 Singapore: https://vimeo.com/1136158416

## So what's up?

As mentioned in my previous freelancing blogpost, I have started an couple of assignments in collaboration with Honu Robotics. One of them is trying to get to have windows on the buildfarm. Why? well ROS2 infrastrcuture is currently running on 2 instances, namely:

* build.ros2.org for packaging
* ci.ros2.org for CI of the core packages

To maintain both these instances has been quite a big piece of work for the Infra PMC, so the hope is to be able to move this all to the buildfarm only. For a long time the fact that Windows was not able to run reiably has been a big blocker to make that happen. However, thanks to the wonderful project pixi, it is now technically possible to move necessary jobs to the buildfarm. And that is what this project I was involved with was trying to jumpstart at least. .


However, the work didn't mean that awe were able to just copy past the work that has been done on the ci.ros2.org (kudsdos to chris lancente of implementing that.). For the buildfarm we will need to split things up in a decentralized way of handling dependencies. So each package we will need to create the exct enviormoent with the dependenccies as depicted in the package,xmls. Each package packae, scripts steps and docker files are generated from templates, instead of provigin th full docker file and scripts that already contain it all for th entirety of ROS2.

## The leaning tower of PRS

The scope for the project initially was small, we wantd to gnerate Devel jobs for windows 11. So Devel jobs because a lot of th development will be handy in the future. Also these can automatically lead to PR jobs and are very much translatable to CI jobs. Ament_package because it is an simple package without any ROS dependencies, and wince we don't package ROS packages ourselves we can just focus on this one. 

In the mean time the goal is to stay as close as possible on how the jobs are done on the linux runners. But here ofcourse it is important to note that there are many differences between the 2 OSes. The biggest differences is the way that the packages are being handled, which will be done with conda packages. 

So yes, what was initially thought that this was not a simple copy paste was right. So far I have 2000 lkines of code and about 20 PRs in the air, 9 of which are in this [PR stack](https://github.com/ros-infrastructure/ros_buildfarm/stack/1176) right now. So perhaps best to explain this leaning tower of pull request a bit more cleanly.

## Devel jobs, the base of many things

So before we dig into what I've done, let's first step back into basics on how these jobs work. So for devel jobs, PR jobs and CI jobs, this is the basic part of how the chain works. Locally the maintianers will generate a job on their PCs, which results in the steps that the jenkins instance has to perform. These steps are uploaded to the buildfarm (but usually a test buildfarm to try it out as I am now doing). 

Then on an online runner on this huge buildfarm server, the first tasks is to make a Dockerfile for the ROS package, which is the generator docker file. Then it will build and run that docker file, which resolves the dependencies for the package, and renders the task dockerfiles for that package. So yes, it's a dockerfile creating another dockerfile... but luckily it does not run it within the container or else you'll have dockerception!

So the jenkins steps continues and runs the task container generated by the Generator Container, where it will install the dependencies, build the package, install the package, and test them. For devel-jobs, usually there are 2 containers, namely one focussed on tjus the build and install, and the other on the build and tests (so hence the plural). Still with me?

So everytime the main branch of a package gets an new commit on master, this online runner puts these jenkins steps in action, which it polls every hour. So it makes a new generator container, which creates the task containers, builds/tests and presents the results. For PR jobs, it does that everytime there is an commit on the PR, but pretty much in the same fashion. 

CI jobs run in the same manner more or or less, for the exception of an important thing, it runs usually an collection of packages. So it is usuall used for the full ros2 core code base which means that it also needs some ros2.repos as well. But bascially the principle is the same with the generation and task docker files and the dependency per package (or package set) strategy. 


![image](images/buildfarm_ubuntu.png){ .center}
*<p style="text-align: center;">TBD</p>*

## Jobs on windows versus ubuntu

Now we get a bit closer to what I've been doing at this project, because the buildfarm has been developed with mostly one OS in mind, and that is Ubuntu. That means that there are many assumptions fixed in the development.  In the above image, I've tried to indicate what is in particular ubuntu specific in orange:

* It assumes the local development environment is Ubuntu
* It assumes scripts on the runner are executed in shell (.sh scripts)
* Rosdep assumes by standard Deb packages, 
* Package versions are ensured by the apt cache, which "should" be constant between both the generator and task container.

![image](images/buildfarm_windows.png){ .center}
*<p style="text-align: center;">TBD</p>*

So these are ofcourse things that needed to be addressed. So first of all we had to start that local development was at all possible for windows 11, as that is what was necessary for a huge duration of my development (at least in the first month). Moreover, we also needed to make sure that the windows runners can also execute the Then we add the package format mapping (in this case, windows: conda versus ubuntu: deb). Then we will add windows docker file templates, which are used by the jenkins step to render the generator conrtainerdocker files. The docker container need to also run on exactly the same server image as the runner.

In this generator container, the depencies are resolved of the selected package with rosdep for conda, a relative new addition to the tool. This will resolve the dependencies as is, and generates an pixi.toml file, which is an standard fromat that the Pixi package dependency manager is handling. Then pixi resolves the dependencies and makes an .lock file that indicates the necessary versions, since windows/conda does not have a n apt cache equivelant. Then it generateds the windows specific Task dockerfiles and delivers this together with the pixi.toml and .lock file to make sure that the dependencies stay contant.

Then we head over to the task containers. That will also receive the pixi files and make sure that it installs EXACTLY those versions. Then it build the packages with MSVC and visual studio (ubuntu does this with GCC and make), and installs and test them, which in many ways is quite similar to ubuntu but with .bat scripts instead and with the expection of some environment variable. However, within the containers there is always the case that there will be connections drops, so we need to add retries that pixi tries it again every once in a while, simily how that is being done for apt on ubuntu.

## Implementation strategy

To go completely into detial will be very hard to do with a freshly readed blogopst (yeah this is meant to be a light weight blogpost!), so I leave the details for in the windows ticket. But there was definitely an strategy that I conducted. For the first PR, 1170 it was mostly to get it to work on my windows machine. 1172 adds the windows: conda relation so it will work in the mean time, while setting up guards to the other jobs. 1173 and 1174 adds docker file templates and generation for the task container 

Then the rosdep and pixi file generation is done in 1177, which is used in 1178 for the task container to install the dependencies. For 1177 in particular, we needed to also add the conda keys to rosdep which has been mergec already. Then some added addtions to make the task containers to run suitable in the windows container in terms of environments in 1181. 

So up to this point, this were all things I could do locally, from 1184 I implemented the steps for the jenkins XML to benerate in batch so we can actually start testing on the test buildfarm, which you would think that would be the first thing I'd try but it was much handier to try things out locally first. Now that we actually are able to run things on the test buildfarm, now we can get cracking, and implement some fine tuning things like retry scripts for pixi (1190) and cleaning up scripts, but what really needs to be cleaned up might just become apperent after running the jobs for a longer duration of time.

And if you were wondering, absolutely I used coding agents for this. But no, I did not pick the largest model there is and said "Please put windows on the buildfarm, make no mistakes", I've spent a lot of time designing the plan, the harness and the utilization with agents in the best efficient way that I can. That took a long of time but as soon that was on, the shinkansen was off.

## What can still be improved?

So as mentioned before, the biggest factor is that we don't have official ROS conda packages yet, so for devel and PR jobs we are very limited in devel and PR jobs that does not contain any ROS package dependencies, as such as ament_package. That doesn't mean that we are stuck now though, since having done this has reveiveled a part of the CI jobs which uses the same pattern, so at least we were able to run a prototype ahead of time for a build up to rclutils (which also need more conda keys). Also, ament_package only exercises the python part of it all, at least the ci builds also received that MSbuild need to have some extra build arguments in order to make it work (in particur the double install). 

Moreover, the conda/pixi handling of things can also be improved. rosdep can read conda keys but it can't install conda packages with pixi yet, so that is still an future improvement but there are PRs for that open (enter PR). Also there is an package called pixi-ros which is still an experimental libary (https://github.com/ruben-arts/pixi-ros) but this can be intersting to keep an eye on if it becomes more official. Moreover, pixi has retries in there already, so it is just a matter of reigniting the discussion on the repository for the need of it, and then we would not need a seperate script for that any more. Moreover, we need to add conda keys for conda-forge for all of the core ros packages but we can take that as we go.

Otherwise, these jobs will need to be battle tested a little bit more for a longer duration of time, on the test buildfarm and eventualy on the actual buildfarm!

## What's next?

So sadly this open source project will come to an end. It is rare to find oppertunities like this but one thing is for certain, I underatnd the buildfarm much much better now, so this really enabled me to dig into it! I was coasting a bit too long on the half beginner half intermediate phase, and this really proppelled me into an expert infra person. and that is something I am really thankful for. Now I have an long duration project that I can very much monitor now in my open source time. 

So my plans are to complete the devel/PR jobs (with the limit to only non-ros package depended ros packages), to setup ci jobs based on the same recepte now I know the prototype works. And then eventually see if someone can take up the torch of setting up conda packages on the buildfarm. Ofcourse I hope that I can be involved with that, and if not, I hope they'll be reading my tickets and this blogpost!

Much thanks for honu robotics for this oppertunity. And for anyone that is thinking, oh I have been wanting to have this taken care off or this new feature of the OSRF project that we don't have time for: I would LOVE to take on more deep dive open source projects like this. 


% pixi tool by prefix for resolving dependencies
% batch instead of bash.
% pixi retries as well.
% smaller server

