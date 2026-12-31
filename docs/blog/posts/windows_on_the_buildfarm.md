---
title: "Windows on the buildfarm"
date:
  created: 2026-12-28
  updated: 2026-12-30
draft: true
categories: 
    - robotics
authors:
  - kim
comments: false
links:
  - "Windows on the buildfarm tracking issue": https://github.com/ros-infrastructure/ros_buildfarm/issues/1165
  - "Discourse: Windows implementation ongoing on the Buildfarm": https://discourse.openrobotics.org/t/windows-implementation-ongoing-on-the-buildfarm/61057
  - "Robotics on Windows, Are You Mad?!": https://www.mcguirerobotics.com/blog/2025/03/14/robotics-on-windows-are-you-mad/
  - "ROS 2: Across the Windows-Verse": https://www.mcguirerobotics.com/blog/2025/06/02/ros-2-across-the-windows-verse/
  - "Free roaming for 20 months: Current consulting updates": https://www.mcguirerobotics.com/blog/2026/12/17/free-roaming-for-20-months-current-consulting-updates/
---

<script data-goatcounter="https://knmcguire.goatcounter.com/count"
async src="//gc.zgo.at/count.js"></script>

[![](images/windowsonbuildfarm.png){width=100}](windows_on_the_buildfarm.md)


_For the last two months I've been working on getting Windows onto the ROS 2 buildfarm. In this post I explain how buildfarm jobs work under the hood, why Windows isn't just a copy-paste of what ci.ros2.org already does, and how a 'small' project turned into a leaning tower of pull requests._


<!-- more -->

![image](images/windowsonbuildfarm.png){width=500 .center}
*<p style="text-align: center;">The infrastructure robot working on Windows! Adapted from the <a href="https://infrastructure.openrobotics.org/">OSRA Infrastructure Project</a> logo, with a window added.</p>*

## Releasing your ROS package

Before we start, you might need a bit of background on the ROS buildfarm. Many of you who have worked with ROS have probably started a GitHub repository with a ROS package and maintained it yourself, and in most cases that is perfectly fine. However, the larger your project grows, and more importantly, the more people start using your work, the more it makes sense to take a more official step: setting up CI and packaging your ROS package.

## The ROS buildfarm

Of course you can take all of that upon yourself, with GitHub Actions or your own runners, but there is a whole team and infrastructure that can do this for you! Enter the ROS buildfarm. Once your package is released, your users can simply do:

```
sudo apt install ros-lyrical-my-ros2-driver
```

The user doesn't need to build the package, and more importantly, doesn't need to set up the exact dependencies in their environment, as that all comes prepackaged. What is perhaps not used as much as we'd like, is that once you have a released package, the buildfarm also gives you CI for free, which can catch regressions for you. Every time the main branch is updated, or someone opens a PR on your repository (if you enable PR testing), it automatically runs all the checks for you.

You can read how to release a package in the [ROS 2 documentation](https://docs.ros.org/en/rolling/How-To-Guides/Releasing/Releasing-a-Package.html), and see the status of all Rolling packages on the [status page](https://repo.ros2.org/status_page/ros_rolling_default.html). If you want to know more about the buildfarm, these talks are a good start:

* [ROSCon 2022 Kyoto](https://vimeo.com/showcase/9954564?video=767169376)
* [ROSCon 2025 Singapore](https://vimeo.com/1136158416)

## So what's up?

As mentioned in my [previous freelancing blogpost](freelancing_1year_8months.md), I started a couple of assignments in collaboration with Honu Robotics. One of them was getting Windows onto the buildfarm. Why? Well, the ROS 2 infrastructure currently runs on two Jenkins instances:

* [build.ros2.org](https://build.ros2.org) for packaging
* [ci.ros2.org](https://ci.ros2.org) for CI of the core packages

Maintaining both of these is quite a lot of work for the Infrastructure PMC, so the hope is to eventually move everything to the buildfarm alone. For a long time, the big blocker was Windows: it has no native package manager to install the dependencies of each package separately. Thanks to the wonderful [Pixi](https://pixi.sh) project by prefix.dev, which uses conda packages, that is now technically possible. This project was meant to jumpstart that.


However, that didn't mean we could just copy-paste what has already been done on ci.ros2.org (kudos to Chris Lalancette for implementing that!). ci.ros2.org uses one curated environment with all the dependencies for the whole of ROS 2. The buildfarm works in a decentralized way instead: for each package, it creates an environment with exactly the dependencies listed in that package's package.xml. The scripts, job steps and Dockerfiles are all generated from templates per package, instead of one Dockerfile and set of scripts that cover the entirety of ROS 2.

## The leaning tower of PRs

The initial scope of the project was small: generate devel jobs for Windows, for a single package. Devel jobs, because a lot of that work will be useful later, and because they lead almost directly to PR jobs and translate well to CI jobs. The package was ament_package, because it is a simple package without any ROS dependencies. That matters, since there are no official ROS conda packages yet (more on that later).

At the same time, the goal was to stay as close as possible to how the jobs run on the Linux runners. Of course there are many differences between the two operating systems, and the biggest one is how dependencies are handled, which on Windows is done with conda packages.

So yes, the suspicion that this would not be a simple copy-paste turned out to be right. So far I have about 2000 lines of code and about 20 PRs in the air, 11 of which are stacked on top of each other right now (9 ready for review and 2 drafts), all listed in the [tracking issue](https://github.com/ros-infrastructure/ros_buildfarm/issues/1165). So let me explain this leaning tower of pull requests a bit more clearly.

## Devel jobs, the base of many things

Before digging into what I've done, let's step back to the basics of how these jobs work. Devel, PR and CI jobs all follow roughly the same chain. A script generates the job, which produces the steps the Jenkins instance has to perform. On the real buildfarm this is done by reconfigure jobs on the buildfarm itself, but you can also run it from your own PC and upload the job to a test buildfarm to try things out, as I'm doing now.

Then, on an online runner of the buildfarm, the first task is to render a Dockerfile for the package: the generator Dockerfile. Jenkins builds and runs that container, which resolves the dependencies of the package and renders the task Dockerfiles for it. So yes, it's a Dockerfile creating another Dockerfile... but luckily the task containers are not run inside the generator container, or else we'd have Dockerception!

The Jenkins steps then continue by running the task containers that the generator container produced. These install the dependencies, build the package, install it and test it. For devel jobs there are usually two task containers: one focused on building and installing, and one on building and testing (hence the plural). Still with me?

Every time the main branch of a package gets a new commit, this chain is set in motion (Jenkins polls the repository for changes). It creates a new generator container, which creates the task containers, which build, test and report the results. PR jobs do the same, but for every new commit on a pull request.

CI jobs work more or less the same way, with one important difference: they usually build a whole collection of packages, typically the full ROS 2 core, so they also need a `.repos` file. But the principle stays the same: a generator container, task containers, and dependencies resolved per package (or package set).

![image](images/buildfarm_ubuntu.png){ .center}
*<p style="text-align: center;">How a devel, PR or CI job runs on the buildfarm for Ubuntu. Everything in orange is specific to Ubuntu.</p>*

## Jobs on Windows versus Ubuntu

Now we're getting closer to what I've been doing, because the buildfarm has been developed with mostly one OS in mind, and that is Ubuntu. That means that a lot of assumptions are baked into the code. In the image above, I've marked the Ubuntu-specific parts in orange:

* The local machine that generates the jobs runs Ubuntu.
* The Jenkins job steps run as shell (.sh) scripts.
* rosdep resolves dependencies to Debian packages, installed with apt.
* Package versions are kept consistent through the apt cache, which "should" be the same in both the generator and the task containers.
* Packages are built with GCC and Make.

<div class="pr-map" markdown="span">
![image](images/buildfarm_windows.png){ .center}
<a href="https://github.com/ros-infrastructure/ros_buildfarm/pull/1170" target="_blank" rel="noopener" title="ros_buildfarm#1170: Make path parse and executable finding OS agnostic (port #1167)" aria-label="ros_buildfarm#1170: Make path parse and executable finding OS agnostic (port #1167)" style="left: 8.16%; top: 15.65%; width: 5.40%; height: 10.14%;"></a>
<a href="https://github.com/ros-infrastructure/ros_buildfarm/pull/1172" target="_blank" rel="noopener" title="ros_buildfarm#1172: Add Windows-conda targets with guards" aria-label="ros_buildfarm#1172: Add Windows-conda targets with guards" style="left: 19.61%; top: 27.33%; width: 5.49%; height: 9.81%;"></a>
<a href="https://github.com/ros-infrastructure/ros_buildfarm/pull/1173" target="_blank" rel="noopener" title="ros_buildfarm#1173: Add a Windows devel task-generator Dockerfile template" aria-label="ros_buildfarm#1173: Add a Windows devel task-generator Dockerfile template" style="left: 45.75%; top: 34.47%; width: 5.49%; height: 9.98%;"></a>
<a href="https://github.com/ros-infrastructure/ros_buildfarm/pull/1174" target="_blank" rel="noopener" title="ros_buildfarm#1174: Devel job generation accepts windows targets and generate dockerfile" aria-label="ros_buildfarm#1174: Devel job generation accepts windows targets and generate dockerfile" style="left: 51.97%; top: 26.76%; width: 5.49%; height: 9.98%;"></a>
<a href="https://github.com/ros-infrastructure/ros_buildfarm/pull/1177" target="_blank" rel="noopener" title="ros_buildfarm#1177: Generate and lock a Pixi environment for Windows devel jobs" aria-label="ros_buildfarm#1177: Generate and lock a Pixi environment for Windows devel jobs" style="left: 57.19%; top: 51.74%; width: 5.53%; height: 9.81%;"></a>
<a href="https://github.com/ros-infrastructure/ros_buildfarm/pull/1178" target="_blank" rel="noopener" title="ros_buildfarm#1178: Add Windows devel task Dockerfiles that install from the Pixi lock" aria-label="ros_buildfarm#1178: Add Windows devel task Dockerfiles that install from the Pixi lock" style="left: 86.35%; top: 36.01%; width: 5.44%; height: 9.73%;"></a>
<a href="https://github.com/ros-infrastructure/ros_buildfarm/pull/1181" target="_blank" rel="noopener" title="ros_buildfarm#1181: Run the devel build scripts on Windows" aria-label="ros_buildfarm#1181: Run the devel build scripts on Windows" style="left: 86.57%; top: 54.74%; width: 5.44%; height: 9.98%;"></a>
<a href="https://github.com/ros-infrastructure/ros_buildfarm/pull/1184" target="_blank" rel="noopener" title="ros_buildfarm#1184: Generate Windows devel jobs with batch build steps" aria-label="ros_buildfarm#1184: Generate Windows devel jobs with batch build steps" style="left: 15.16%; top: 44.04%; width: 5.44%; height: 9.73%;"></a>
<a href="https://github.com/ros-infrastructure/ros_buildfarm/pull/1190" target="_blank" rel="noopener" title="ros_buildfarm#1190: Git and pixi retries script on windows devel jobs" aria-label="ros_buildfarm#1190: Git and pixi retries script on windows devel jobs" style="left: 67.99%; top: 39.09%; width: 5.53%; height: 9.89%;"></a>
</div>
*<p style="text-align: center;">The same chain for Windows. The blue parts are Windows specific, and the green diamonds show which ros_buildfarm PR addresses which part (click a diamond to open its PR).</p>*

So all of these needed to be addressed. First of all, generating jobs locally had to work on Windows 11 at all, since that is what I developed on for a big part of the project (at least the first month). The Jenkins job steps on the Windows runners run as batch scripts instead of shell scripts. Then we added the package format mapping (Windows: conda, versus Ubuntu: deb), and Windows Dockerfile templates, which the Jenkins steps use to render the generator Dockerfile. Windows containers also need to run on the same Windows Server version as the host (with process isolation, which the jobs use), so the runner and all containers use Windows Server 2025.

In the generator container, the dependencies of the package are resolved with rosdep for conda, which is a relatively new addition to the tool. From those, it generates a pixi.toml file, the standard format of the Pixi package manager. Pixi then resolves the dependencies and creates a pixi.lock file with the exact versions, since Windows/conda has no equivalent of the apt cache. Finally, it renders the Windows-specific task Dockerfiles and hands them over together with the pixi.toml and pixi.lock, so that the dependency versions stay the same.

Then we head over to the task containers. They receive the Pixi files and install EXACTLY those versions. Then they build the package with MSVC and MSBuild (instead of GCC and Make), install it and test it. In many ways that is quite similar to Ubuntu, but with .bat scripts and some different environment variables. Also, network connections inside containers will drop every now and then, so Pixi needs to retry downloads, similar to how that is done for apt on Ubuntu.

## Implementation strategy

Going into all the details would be too much for this (supposedly lightweight!) blogpost, so I'll leave those to the PRs and the [Windows on the buildfarm tracking issue](https://github.com/ros-infrastructure/ros_buildfarm/issues/1165). But there definitely was a strategy, and you can follow it in the green diamonds of the image above:

* [#1170](https://github.com/ros-infrastructure/ros_buildfarm/pull/1170) makes job generation work on my Windows machine at all.
* [#1172](https://github.com/ros-infrastructure/ros_buildfarm/pull/1172) adds the Windows: conda mapping, while putting guards on the other job types so they don't break in the meantime.
* [#1173](https://github.com/ros-infrastructure/ros_buildfarm/pull/1173) and [#1174](https://github.com/ros-infrastructure/ros_buildfarm/pull/1174) add the Dockerfile templates and their rendering.
* [#1177](https://github.com/ros-infrastructure/ros_buildfarm/pull/1177) resolves the dependencies with rosdep and generates the Pixi files. For this we also needed to add conda rules to rosdistro for rosdep, which have been merged already.
* [#1178](https://github.com/ros-infrastructure/ros_buildfarm/pull/1178) uses those Pixi files to install the dependencies in the task containers.
* [#1181](https://github.com/ros-infrastructure/ros_buildfarm/pull/1181) makes the build and test scripts that run inside the task containers work on Windows.

Up to this point, I could do everything locally. From [#1184](https://github.com/ros-infrastructure/ros_buildfarm/pull/1184) on, the Jenkins job steps are generated as batch scripts, so we can actually start testing on the test buildfarm. You might think that would be the first thing to try, but it was much handier to try things out locally first. Now that the jobs run on the test buildfarm, we can start with the fine-tuning, like retries for git and Pixi ([#1190](https://github.com/ros-infrastructure/ros_buildfarm/pull/1190)) and cleanup scripts. What really needs cleaning up might only become apparent after running the jobs for a longer period of time. And yes, it works! First, four kinds of Windows jobs ran green on the test buildfarm as jobs I set up by hand: devel jobs for ament_package (a Python package) and osrf_testing_tools_cpp (a plain CMake package), a PR job, and a prototype CI job that builds 54 packages up to rcutils.

Then, on 30 December, I let the test buildfarm do it the way the real buildfarm would. Its own reconfigure job read a test config and generated Windows devel jobs for the four Rolling repositories that have no ROS dependencies and whose conda rules are all upstream: ament_package, googletest, osrf_testing_tools_cpp and urdfdom_headers. It also generated PR jobs for two of them. All six went green, including a PR job on an actual upstream ament_package pull request! By New Year's Eve it covered google_benchmark_vendor as well, so the farm now generates devel jobs for five repositories and PR jobs for three, and a second reconfigure job generates a nightly Windows CI job up to rcutils that uses only upstream conda rules.

![image](images/buildtest_rdev_windows.png){ .center}
*<p style="text-align: center;">The Windows devel jobs on the test buildfarm, generated by the buildfarm itself.</p>*

Over the holidays, the devel and CI jobs also ran on a timer, to see how they behave without anyone watching. That taught us something right away, but more on that below.

One rule I kept throughout: the output for the Ubuntu jobs had to stay byte-for-byte the same, checked against a baseline. That held for every PR up to #1184, so the reviewers only had to judge the Windows part and nobody had to worry about breaking the Linux buildfarm. #1190 is the one deliberate exception: the Windows retries reuse the same git retry script as Linux, so its text in the Linux jobs changes a little, but what the Linux jobs do stays the same.

And if you were wondering: absolutely, I used coding agents for this. But no, I did not pick the largest model there is and say "Please put Windows on the buildfarm, make no mistakes". I spent a lot of time designing the plan, the harness and how to use the agents as efficiently as I could. That took a long time, but as soon as that was in place, the shinkansen was off.

Of course I reviewed and tested everything myself, and I've had lengthy discussions with my agents about why certain things were implemented in a certain way. That way I understood the buildfarm even better! In any case, the rules in the [OSRF policy on generative tools](https://github.com/openrobotics/osra-policies-and-procedures/blob/main/OSRF%20Policy%20on%20the%20Use%20of%20Generative%20Tools%20(%E2%80%9CGenerative%20AI%E2%80%9D)%20in%20Contributions.md) are clear. Pro tip: add these rules to your agent harness, and your agent will flat out refuse to do the commits and write the PR descriptions for you, even when you're tired and just want to get things over with (ugh, ugh). We are all still learning how to work properly in this new way.

## What can still be improved?

As mentioned before, the biggest limitation is that we don't have official ROS conda packages yet. So for now, devel and PR jobs only work for packages without any ROS dependencies, like ament_package and osrf_testing_tools_cpp. That is only 7 of the 101 repositories in ros2.repos. That doesn't mean we're stuck though. CI jobs follow the same pattern, so I was able to run a prototype CI build ahead of time, up to rcutils (which needed some more conda keys). Since ament_package only exercises the Python side of things, the CI build also taught us that MSBuild needs some extra build arguments to make it work (in particular for the double install).

The conda/Pixi handling can also be improved. rosdep can resolve conda keys, but it can't install them with Pixi, so for now ros_buildfarm writes the pixi.toml itself. There is also [pixi-ros](https://github.com/ruben-arts/pixi-ros), which is still experimental but worth keeping an eye on if it becomes more official. Pixi also already has retries built in, so it's a matter of reigniting the [discussion on its repository](https://github.com/prefix-dev/pixi/issues/1994) about our use case, and then we wouldn't need a separate retry script anymore. And we need conda rules for the dependencies of all the core ROS packages. The 28 that the CI prototype needed are now merged in rosdistro, and the rest we can add as we go.

The Windows images are also quite big: about 17 GB for the generator image and 27 GB for each task image (luckily they share layers on a worker), and there is no automatic cleanup for them yet on the Windows workers. The holiday timers made that very concrete: in two days, the Windows worker went from 35 to 108 images, 98 of them untagged leftovers of earlier builds. I cleaned them up by hand with a small script in the Jenkins script console, which freed about 50 GB, but Windows workers will need that Docker cleanup on a schedule. Additionally, smaller images, or caching the Pixi downloads, would make life easier for the servers.

Otherwise, these jobs need to be battle-tested for a longer period of time, first on the test buildfarm and eventually on the actual buildfarm!

## What's next?

The funded part of this project wraps up at the end of the year, but don't worry, I'm not going to drop it like it's hot! It's rare to find opportunities like this, but one thing is for certain: I understand the buildfarm much, much better now. I had been coasting in the half-beginner, half-intermediate phase for a bit too long, and this really propelled me towards being an expert infra person, which I'm really thankful for.

So I'll keep supervising this in my open source time, and work on getting it all the way to running CI jobs. My plans are to get the PR stack reviewed and merged, and to set up proper CI jobs following the same recipe, now that I know the prototype works. Once the stack is merged and deployed, the config for build.ros2.org itself ([ros_buildfarm_config#410](https://github.com/ros2/ros_buildfarm_config/pull/410)) can follow, with the recipe that already worked on the test buildfarm. Windows workers for the real buildfarm are already being worked on by the infrastructure team ([cookbook-ros-buildfarm#214](https://github.com/ros-infrastructure/cookbook-ros-buildfarm/pull/214)), and before Windows jobs run there unattended, those workers will also need the scheduled Docker cleanup. And then hopefully someone can take up the torch of building ROS conda packages on the buildfarm. Of course I hope I can be involved with that, and if not, I hope they'll read my tickets and this blogpost! If you want to follow along, the [tracking issue](https://github.com/ros-infrastructure/ros_buildfarm/issues/1165) has the list of PRs and the next plans. And if you have thoughts on the design choices, like batch scripts instead of bash or one Pixi lock file per job, please join the discussion in my [Discourse post](https://discourse.openrobotics.org/t/windows-implementation-ongoing-on-the-buildfarm/61057)!

Many thanks to Honu Robotics for this opportunity. And for anyone thinking "I've been wanting someone to take care of this, or to build that new feature for an OSRF project, but we don't have time for it": I would LOVE to take on more deep-dive open source projects like this.
