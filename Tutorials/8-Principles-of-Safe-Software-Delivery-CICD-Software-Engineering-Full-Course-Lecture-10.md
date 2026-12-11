# 8 Principles of Safe Software Delivery (CI/CD) | Software Engineering Full Course, Lecture 10

## Full tutorial link > https://www.youtube.com/watch?v=JY5ktB31Evo

## Written guide, chapter notes and full transcript > https://furkangozukara.com/videos/roll-back-to-v1-it-can-t-read-the-300-new-records-software/


[![8 Principles of Safe Software Delivery (CI/CD) | Software Engineering Full Course, Lecture 10](https://i.ytimg.com/vi_webp/JY5ktB31Evo/maxresdefault.webp)](https://www.youtube.com/watch?v=JY5ktB31Evo "8 Principles of Safe Software Delivery (CI/CD) | Software Engineering Full Course, Lecture 10")

<table><tr><td><b>🌐&nbsp;Website</b></td><td><a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/furkangozukara.com-Apps%2C%20Tutorials%20%26%20Courses-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="furkangozukara.com"></a></td></tr><tr><td><b>📺&nbsp;Watch&nbsp;&amp;&nbsp;join</b></td><td><a href="https://www.youtube.com/@SECourses"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&logo=youtube&logoColor=white" alt="SECourses on YouTube"></a> <a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-SECourses-F96854?style=for-the-badge&logo=patreon&logoColor=white" alt="SECourses on Patreon"></a> <a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/discord/772774097734074388?style=for-the-badge&label=Discord&logo=discord&logoColor=white&color=5865F2" alt="SECourses Discord"></a></td></tr><tr><td><b>🎓&nbsp;Udemy&nbsp;courses</b></td><td><a href="https://www.udemy.com/course/comfyui-complete-course-ai-image-generation-editing/?referralCode=A5E3ABF2CE7B485DA84E"><img src="https://img.shields.io/badge/Udemy-ComfyUI%20%26%20FLUX-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: ComfyUI & FLUX"></a> <a href="https://www.udemy.com/course/generative-ai-image-video-audio-swarmui/?referralCode=5CD89FCFD44030920A8F"><img src="https://img.shields.io/badge/Udemy-AI%20Video%20%26%20Image-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: AI Video & Image"></a> <a href="https://www.udemy.com/course/ai-video-upscaling-upscale-videos-photos-4k/?referralCode=E3A1D9E8D599D577605F"><img src="https://img.shields.io/badge/Udemy-AI%20Upscaling-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: AI Upscaling"></a> <a href="https://www.udemy.com/course/lora-training-ai-model-fine-tuning-train-your-own-ai/?referralCode=9147E67185C11E16ABE4"><img src="https://img.shields.io/badge/Udemy-LoRA%20Training-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: LoRA Training"></a></td></tr><tr><td><b>🔗&nbsp;Follow</b></td><td><a href="https://www.linkedin.com/in/furkangozukara/"><img src="https://img.shields.io/badge/LinkedIn-Furkan%20G%C3%B6z%C3%BCkara-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Furkan Gözükara on LinkedIn"></a> <a href="https://x.com/FurkanGozukara"><img src="https://img.shields.io/badge/X-@FurkanGozukara-000000?style=for-the-badge&logo=x&logoColor=white" alt="Furkan Gözükara on X"></a> <a href="https://medium.com/@furkangozukara"><img src="https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white" alt="Furkan Gözükara on Medium"></a> <a href="https://civitai.com/user/SECourses/articles"><img src="https://img.shields.io/badge/CivitAI-Articles-1971C2?style=for-the-badge&logo=civitai&logoColor=white" alt="SECourses on CivitAI"></a> <a href="https://www.deviantart.com/monstermmorpg"><img src="https://img.shields.io/badge/DeviantArt-Gallery-05CC47?style=for-the-badge&logo=deviantart&logoColor=white" alt="DeviantArt gallery"></a></td></tr><tr><td><b>☕&nbsp;Support</b></td><td><a href="https://www.buymeacoffee.com/DrFurkan"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-DrFurkan-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee"></a> <a href="https://hits.sh/github.com/FurkanGozukara/Stable-Diffusion/blob/main/Tutorials/8-Principles-of-Safe-Software-Delivery-CICD-Software-Engineering-Full-Course-Lecture-10.md"><img src="https://hits.sh/github.com/FurkanGozukara/Stable-Diffusion/blob/main/Tutorials/8-Principles-of-Safe-Software-Delivery-CICD-Software-Engineering-Full-Course-Lecture-10.md.svg?style=for-the-badge&label=Views&color=0EA5E9&labelColor=1F2937" alt="Page views"></a></td></tr></table>


Lecture 10 of the Software Engineering course. In Campus Rooms, a fictional room-booking service, release CH-01 shows a green badge: all seven gates passed. Is it ready for users? Eight interactive scenes follow one change to production and the evidence that must travel with it.

Written guide, chapter notes and full transcript: [https://furkangozukara.com/videos/roll-back-to-v1-it-can-t-read-the-300-new-records-software/](https://furkangozukara.com/videos/roll-back-to-v1-it-can-t-read-the-300-new-records-software/)

Links:

SECourses Patreon: [ [https://www.patreon.com/SECourses](https://www.patreon.com/SECourses) ]

SECourses Discord: [ [https://discord.com/servers/software-engineering-courses-secourses-772774097734074388](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) ]

You will place each check before the decision it protects, tell continuous integration, delivery and deployment apart, promote the artifact you checked and check its settings, separate deployment from exposure, recover with stored data and sent emails in view, read five DORA measures with their denominators and write a release record that states its risks.

Topics: CI/CD, continuous integration, continuous delivery, continuous deployment, pipeline gates, build artifacts, provenance, configuration, feature flags, rollback, forward recovery, DORA metrics, release readiness.

Jump to any scene, the principles, the checks or the sources.

Chapters:

[00:00:00](https://youtu.be/JY5ktB31Evo?t=0) All checks passed. Is release CH-01 ready for users?

[00:01:05](https://youtu.be/JY5ktB31Evo?t=65) Three questions the green badge cannot answer

[00:01:54](https://youtu.be/JY5ktB31Evo?t=114) From Week 9's rules to a change reaching users

[00:02:55](https://youtu.be/JY5ktB31Evo?t=175) The case: Ari, Bo, booking B-001 and two rules

[00:03:37](https://youtu.be/JY5ktB31Evo?t=217) Scene 1: which gate stops a wrong change?

[00:05:23](https://youtu.be/JY5ktB31Evo?t=323) Static checks pass: nobody gave them rule R-02

[00:05:54](https://youtu.be/JY5ktB31Evo?t=354) Case 120 fails, so the focused checks stop the change

[00:06:23](https://youtu.be/JY5ktB31Evo?t=383) Revision two passes all seven gates; A-101 is recorded

[00:07:15](https://youtu.be/JY5ktB31Evo?t=435) CH-02 from an automated assistant drops the owner check

[00:08:23](https://youtu.be/JY5ktB31Evo?t=503) The R-03 cancel matrix fails at the broader checks

[00:09:04](https://youtu.be/JY5ktB31Evo?t=544) Broader checks moved to nightly: A-102 reaches users first

[00:09:54](https://youtu.be/JY5ktB31Evo?t=594) Place each check before the decision it protects

[00:10:31](https://youtu.be/JY5ktB31Evo?t=631) Scene 2: what does continuous actually automate?

[00:10:58](https://youtu.be/JY5ktB31Evo?t=658) Is continuous integration just tests on every push?

[00:11:42](https://youtu.be/JY5ktB31Evo?t=702) Continuous delivery or deployment: who decides the release?

[00:12:34](https://youtu.be/JY5ktB31Evo?t=754) A person decides each release: which practice is it?

[00:13:25](https://youtu.be/JY5ktB31Evo?t=805) Pipeline tools run gates; decisions name the practice

[00:13:51](https://youtu.be/JY5ktB31Evo?t=831) Scene 3: is production running the artifact you checked?

[00:14:33](https://youtu.be/JY5ktB31Evo?t=873) Same source r7, new lock L2: same artifact?

[00:15:04](https://youtu.be/JY5ktB31Evo?t=904) A-103 has another digest, and no check examined it

[00:15:31](https://youtu.be/JY5ktB31Evo?t=931) Promote the recorded artifact A-101 instead of rebuilding

[00:16:08](https://youtu.be/JY5ktB31Evo?t=968) Same artifact, log-only setting: Bo's cancel goes through

[00:17:34](https://youtu.be/JY5ktB31Evo?t=1054) May a verification run publish or read release secrets?

[00:18:30](https://youtu.be/JY5ktB31Evo?t=1110) What provenance and a signature establish

[00:19:13](https://youtu.be/JY5ktB31Evo?t=1153) Scene 4: does deploying code show it to everyone?

[00:19:54](https://youtu.be/JY5ktB31Evo?t=1194) Deployed on every server, exposed to nobody by a flag

[00:20:27](https://youtu.be/JY5ktB31Evo?t=1227) A 5% opt-in cohort: 1 of 200 rebooks failed

[00:20:55](https://youtu.be/JY5ktB31Evo?t=1255) The flag record: owner, stages, recovery and retirement

[00:21:41](https://youtu.be/JY5ktB31Evo?t=1301) From 5% to 50%: was the opt-in cohort representative?

[00:22:24](https://youtu.be/JY5ktB31Evo?t=1344) At 50%, 3% fail on recurring weekly bookings

[00:23:36](https://youtu.be/JY5ktB31Evo?t=1416) Scene 5: does going back to v1 undo v2?

[00:24:15](https://youtu.be/JY5ktB31Evo?t=1455) Rollback to v1: 300 records and 40 emails remain

[00:25:24](https://youtu.be/JY5ktB31Evo?t=1524) v2 also writes duration_minutes, so rollback becomes feasible

[00:26:18](https://youtu.be/JY5ktB31Evo?t=1578) No transition prepared: forward correction plus 40 notices

[00:27:25](https://youtu.be/JY5ktB31Evo?t=1645) Scene 6: do more deployments mean better delivery?

[00:28:30](https://youtu.be/JY5ktB31Evo?t=1710) Deployment frequency and change lead time from 10 records

[00:28:45](https://youtu.be/JY5ktB31Evo?t=1725) Change fail rate and deployment rework rate, both 20%

[00:29:14](https://youtu.be/JY5ktB31Evo?t=1754) Failed deployment recovery time from two failed deployments

[00:29:57](https://youtu.be/JY5ktB31Evo?t=1797) One change counted three times: numbers move, delivery doesn't

[00:31:05](https://youtu.be/JY5ktB31Evo?t=1865) Scene 7: real traffic differs from the test workload

[00:31:51](https://youtu.be/JY5ktB31Evo?t=1911) Production sends 30% week-view searches the tests never ran

[00:32:19](https://youtu.be/JY5ktB31Evo?t=1939) A new load check and a revised search assumption

[00:33:00](https://youtu.be/JY5ktB31Evo?t=1980) Code, configuration or demand: change one factor at a time

[00:34:04](https://youtu.be/JY5ktB31Evo?t=2044) Scene 8: what does a release need beyond green checks?

[00:34:37](https://youtu.be/JY5ktB31Evo?t=2077) The release record: change, checks, affected users, recovery

[00:36:00](https://youtu.be/JY5ktB31Evo?t=2160) Stored format changes: more evidence and a 5% first cohort

[00:37:14](https://youtu.be/JY5ktB31Evo?t=2234) Eight principles, one from each scene of the lecture

[00:37:45](https://youtu.be/JY5ktB31Evo?t=2265) Six checks, each with an answer you can open

[00:39:06](https://youtu.be/JY5ktB31Evo?t=2346) Outside room booking: a rebuilt command-line release package

[00:39:54](https://youtu.be/JY5ktB31Evo?t=2394) Week 11 asks: which observation explains a failure?

[00:40:26](https://youtu.be/JY5ktB31Evo?t=2426) Dated 2026 examples of pipeline, container and flag tools

[00:40:55](https://youtu.be/JY5ktB31Evo?t=2455) This week's terms and the primary sources

Music: Down With Your Getup by Mini Vandals, Accidents Will Happen by Silent Partner, Treasure Hunt by Jeremy Korpas, Sunrise From a Moonbeam by Dan "Lebo" Lebowitz, Tone Seeker, Push Thru by The Grey Room / Golden Palms, Majestic-12 by Alex Jones / Xander Jones, Honey by Corbyn Kites, Easy Sunday by Bad Snacks.

Every change, artifact, setting and record is a simulated teaching example from the fictional Campus Rooms service.

Questions and updates: the pinned comment, the links above and the comments below. Thank you for watching.



### Video Transcription


- [00:00:08](https://www.youtube.com/watch?v=JY5ktB31Evo&t=8) Greetings everyone, and welcome. This is week 10 of the Software Engineering course. Here

- [00:00:13](https://www.youtube.com/watch?v=JY5ktB31Evo&t=13) is a release request for CH-01, and its badge is bright green: all checks passed. CH-01 fixes the

- [00:00:23](https://www.youtube.com/watch?v=JY5ktB31Evo&t=23) R-02 boundary, so exactly 120 minutes should be allowed. The pipeline has finished and the

- [00:00:31](https://www.youtube.com/watch?v=JY5ktB31Evo&t=31) badge is green. Before trusting it, look at what stands behind the badge. Open the badge,

- [00:00:38](https://www.youtube.com/watch?v=JY5ktB31Evo&t=38) and 7 gates appear behind it: integration and build, 3 kinds of checks, then artifact

- [00:00:45](https://www.youtube.com/watch?v=JY5ktB31Evo&t=45) recording and the release decision. Every one of them is green. The artifact A-101 is recorded,

- [00:00:53](https://www.youtube.com/watch?v=JY5ktB31Evo&t=53) and the decision says ready. What do you still need to know before CH-01 reaches users? Pause

- [00:01:00](https://www.youtube.com/watch?v=JY5ktB31Evo&t=60) the video and write your answers down. The badge answers 1 question: did the listed checks pass on

- [00:01:09](https://www.youtube.com/watch?v=JY5ktB31Evo&t=69) what they examined? 3 more questions stay open, and scenes 3 and 5 answer them. Is the artifact

- [00:01:18](https://www.youtube.com/watch?v=JY5ktB31Evo&t=78) users get the one these checks examined? Which settings will production run it with? And if it

- [00:01:24](https://www.youtube.com/watch?v=JY5ktB31Evo&t=84) goes wrong after release, what can be undone? Your list leads to the question for today:

- [00:01:32](https://www.youtube.com/watch?v=JY5ktB31Evo&t=92) what evidence should travel with a change before it reaches users? A green badge is where that

- [00:01:40](https://www.youtube.com/watch?v=JY5ktB31Evo&t=100) question starts. To move between pages, use the arrow buttons at the top right of the deck. The

- [00:01:47](https://www.youtube.com/watch?v=JY5ktB31Evo&t=107) next page sets out what you will be able to do when we are done. Week 9 protected the rules

- [00:01:56](https://www.youtube.com/watch?v=JY5ktB31Evo&t=116) against untrusted requests and dependencies. Now you follow a change, and the evidence attached to

- [00:02:04](https://www.youtube.com/watch?v=JY5ktB31Evo&t=124) it, all the way through to its users. From week 9 you carry 3 things: the permission decision

- [00:02:12](https://www.youtube.com/watch?v=JY5ktB31Evo&t=132) with its matrix of cases, questions about where values come from, and the release inventory with

- [00:02:20](https://www.youtube.com/watch?v=JY5ktB31Evo&t=140) its provenance and signature. By the end you will explain continuous integration, delivery

- [00:02:27](https://www.youtube.com/watch?v=JY5ktB31Evo&t=147) and deployment without tying them to a vendor, and say which evidence a release gate gives you,

- [00:02:34](https://www.youtube.com/watch?v=JY5ktB31Evo&t=154) and where its view ends. You'll explain why the tested artifact, and the production artifact,

- [00:02:42](https://www.youtube.com/watch?v=JY5ktB31Evo&t=162) must be clearly linked; compare deployment, user exposure, rollback and forward recovery; and read

- [00:02:48](https://www.youtube.com/watch?v=JY5ktB31Evo&t=168) a small, balanced set of delivery measures, each with explicit denominators. The case is the same.

- [00:02:57](https://www.youtube.com/watch?v=JY5ktB31Evo&t=177) Ari is U-01, Bo is U-02, and booking B-001 belongs to Ari: room C101, confirmed, from 10 until 11.

- [00:03:08](https://www.youtube.com/watch?v=JY5ktB31Evo&t=188) 2 rules matter today. R-02: a booking lasts 30 through 120 minutes, both included. R-03: you can

- [00:03:19](https://www.youtube.com/watch?v=JY5ktB31Evo&t=199) cancel your own future confirmed booking. Every change, artifact, setting and delivery record here

- [00:03:27](https://www.youtube.com/watch?v=JY5ktB31Evo&t=207) is simulated, with no real delivery platform or team involved. Let's send the first change through

- [00:03:34](https://www.youtube.com/watch?v=JY5ktB31Evo&t=214) the gates. Scene one: which gate stops a wrong change? Follow 1 change through 7 gates, and keep

- [00:03:44](https://www.youtube.com/watch?v=JY5ktB31Evo&t=224) every result attached to the change it checked. 7 gates, from left to right. Integration merges into

- [00:03:53](https://www.youtube.com/watch?v=JY5ktB31Evo&t=233) the shared main line, build compiles and packages from locked inputs, then come the static checks,

- [00:04:01](https://www.youtube.com/watch?v=JY5ktB31Evo&t=241) the focused checks and the broader checks. Under each gate is what it observes. Focused

- [00:04:06](https://www.youtube.com/watch?v=JY5ktB31Evo&t=246) checks try 6 R-02 cases, from 29 to 121 minutes. Broader checks run booking flows and the R-03

- [00:04:16](https://www.youtube.com/watch?v=JY5ktB31Evo&t=256) cancellation matrix. Artifact recording stores the checked artifact and its identity, and the release

- [00:04:25](https://www.youtube.com/watch?v=JY5ktB31Evo&t=265) decision asks whether that recorded artifact may reach users. Below are the change and its evidence

- [00:04:33](https://www.youtube.com/watch?v=JY5ktB31Evo&t=273) table, still empty. Here is revision one of CH-01: line 2 says minutes less than 120, so a booking of

- [00:04:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=283) exactly 120 minutes is refused. Which gate stops this revision? Option A, static checks, because a

- [00:04:51](https://www.youtube.com/watch?v=JY5ktB31Evo&t=291) linter flags it. Option B, focused checks, because case 120 fails. Option C, the release decision,

- [00:04:59](https://www.youtube.com/watch?v=JY5ktB31Evo&t=299) because a reviewer catches it. Pause the video, think about what each gate can see,

- [00:05:04](https://www.youtube.com/watch?v=JY5ktB31Evo&t=304) and choose. Each press of the Step button at the top right moves the demonstration forward 1 state,

- [00:05:13](https://www.youtube.com/watch?v=JY5ktB31Evo&t=313) and Back returns one. First, integration and build pass: the change merges, and it packages

- [00:05:20](https://www.youtube.com/watch?v=JY5ktB31Evo&t=320) from locked inputs. Static checks pass too. Their scope is configured properties only: unused code,

- [00:05:29](https://www.youtube.com/watch?v=JY5ktB31Evo&t=329) type mismatches, known insecure patterns. Nobody gave them R-02, so a wrong boundary

- [00:05:35](https://www.youtube.com/watch?v=JY5ktB31Evo&t=335) looks perfectly normal to them. Specialized static analysis can check richer properties once

- [00:05:42](https://www.youtube.com/watch?v=JY5ktB31Evo&t=342) you supply them. A generic check need not reject minutes less than 120. The independent boundary

- [00:05:50](https://www.youtube.com/watch?v=JY5ktB31Evo&t=350) check handles exactly that case. Now the focused checks run their 6 cases, and case 120 fails:

- [00:06:00](https://www.youtube.com/watch?v=JY5ktB31Evo&t=360) R-02 accepts 30 through 120. The answer is B, and the change stops right here. Look at the rest of

- [00:06:09](https://www.youtube.com/watch?v=JY5ktB31Evo&t=369) the table: broader checks, artifact recording and the release decision were never reached. The token

- [00:06:17](https://www.youtube.com/watch?v=JY5ktB31Evo&t=377) cannot advance just because an animation could move it on. Revision 2 writes minutes less than

- [00:06:25](https://www.youtube.com/watch?v=JY5ktB31Evo&t=385) or equal to 120. The 7 gates run again, every one passes, and A-101 is recorded, with the decision

- [00:06:35](https://www.youtube.com/watch?v=JY5ktB31Evo&t=395) ready. The table now holds both trails side by side. Revision 1 stopped at focused checks,

- [00:06:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=403) and revision 2 passed every gate, up to a ready release decision. Each result stays attached:

- [00:06:51](https://www.youtube.com/watch?v=JY5ktB31Evo&t=411) the claim R-02, 6 duration cases, their pass, and the artifact A-101. That chain is what a

- [00:06:59](https://www.youtube.com/watch?v=JY5ktB31Evo&t=419) release decision reads. The principle: automation should preserve the connection between a claim,

- [00:07:09](https://www.youtube.com/watch?v=JY5ktB31Evo&t=429) a check, its result, and the change being released. On the right, each condition preset

- [00:07:17](https://www.youtube.com/watch?v=JY5ktB31Evo&t=437) changes 1 thing. Choose CH-02: it keeps the boundary fix and also changes the cancel check,

- [00:07:26](https://www.youtube.com/watch?v=JY5ktB31Evo&t=446) and an automated assistant proposed this one. Look at its cancel check. It tests sign in, a

- [00:07:33](https://www.youtube.com/watch?v=JY5ktB31Evo&t=453) cancelled booking and the start time, then returns allowed. Nothing in it asks who owns the booking.

- [00:07:41](https://www.youtube.com/watch?v=JY5ktB31Evo&t=461) CH-02 lets U-02 cancel B-001. Which gate stops it? Option A, focused checks, as before. Option B,

- [00:07:52](https://www.youtube.com/watch?v=JY5ktB31Evo&t=472) static checks scan the assistant's code. Option C, broader checks: the cancel matrix. Pause and

- [00:07:57](https://www.youtube.com/watch?v=JY5ktB31Evo&t=477) decide now. The assistant's change takes the same path. Integration, build and static checks pass,

- [00:08:05](https://www.youtube.com/watch?v=JY5ktB31Evo&t=485) and who proposed a change makes no difference to the gates it meets. Focused checks pass as well:

- [00:08:14](https://www.youtube.com/watch?v=JY5ktB31Evo&t=494) the boundary is fixed. Their scope is R-02, so this pass says nothing about who may cancel.

- [00:08:22](https://www.youtube.com/watch?v=JY5ktB31Evo&t=502) Then the broader checks run the R-03 matrix, and 1 row fails: another user is allowed,

- [00:08:30](https://www.youtube.com/watch?v=JY5ktB31Evo&t=510) where the matrix expects denied. So the answer is C. Everything after follows from that stop.

- [00:08:38](https://www.youtube.com/watch?v=JY5ktB31Evo&t=518) A-102 is not released, and the release decision is blocked, so Bo never gets the chance to cancel

- [00:08:46](https://www.youtube.com/watch?v=JY5ktB31Evo&t=526) Ari's booking. Compare the 2 trails side by side: CH-02 and CH-01 part ways at the broader

- [00:08:55](https://www.youtube.com/watch?v=JY5ktB31Evo&t=535) checks. Proposing a change and passing a gate are different authorities, and week 13 returns

- [00:09:02](https://www.youtube.com/watch?v=JY5ktB31Evo&t=542) to this. Keep CH-02 in mind. In a labeled variant, its broader checks move to a nightly run after the

- [00:09:11](https://www.youtube.com/watch?v=JY5ktB31Evo&t=551) release decision. What happens to CH-02 then? Option A, blocked at broader checks, as before.

- [00:09:19](https://www.youtube.com/watch?v=JY5ktB31Evo&t=559) Option B, blocked at focused checks. Option C, A-102 reaches users first. Pause and lock in your

- [00:09:28](https://www.youtube.com/watch?v=JY5ktB31Evo&t=568) answer. 1 more step. Every gate before the release decision passes. A-102 is recorded and released,

- [00:09:38](https://www.youtube.com/watch?v=JY5ktB31Evo&t=578) and broader checks have yet to run. Then the nightly run comes, after release. The matrix

- [00:09:44](https://www.youtube.com/watch?v=JY5ktB31Evo&t=584) fails: U-02 may cancel B-001. A-102 reached users first: option C. Place a check before the decision

- [00:09:56](https://www.youtube.com/watch?v=JY5ktB31Evo&t=596) it protects. The authorization matrix guards what users can do, so it belongs before release;

- [00:10:03](https://www.youtube.com/watch?v=JY5ktB31Evo&t=603) slower checks with less at stake can run later. So gate placement follows risk and the feedback

- [00:10:10](https://www.youtube.com/watch?v=JY5ktB31Evo&t=610) you need. The variant ends here, and the broader checks go back before the release decision. The

- [00:10:19](https://www.youtube.com/watch?v=JY5ktB31Evo&t=619) principle holds: keep each result tied to its check and to the released change. Next,

- [00:10:26](https://www.youtube.com/watch?v=JY5ktB31Evo&t=626) what the word continuous actually automates. Scene 2: what does continuous actually automate? 3

- [00:10:35](https://www.youtube.com/watch?v=JY5ktB31Evo&t=635) practices share 1 build and 1 set of checks. Find the production release decision in each. 3 lanes:

- [00:10:44](https://www.youtube.com/watch?v=JY5ktB31Evo&t=644) continuous integration, continuous delivery and continuous deployment. Above them sits a

- [00:10:50](https://www.youtube.com/watch?v=JY5ktB31Evo&t=650) common short answer that you have probably heard before: tests run automatically on every push. Is

- [00:10:58](https://www.youtube.com/watch?v=JY5ktB31Evo&t=658) running tests automatically the whole meaning of continuous integration? Option A, no, small

- [00:11:04](https://www.youtube.com/watch?v=JY5ktB31Evo&t=664) changes also merge often. Option B, yes, tests on every push are enough. Option C, yes, as long

- [00:11:11](https://www.youtube.com/watch?v=JY5ktB31Evo&t=671) as all tests run fast. Pause the video now, and choose one. Continuous integration first: small

- [00:11:19](https://www.youtube.com/watch?v=JY5ktB31Evo&t=679) changes merge into shared work often, and every merge is built and checked. Frequent merging is

- [00:11:26](https://www.youtube.com/watch?v=JY5ktB31Evo&t=686) half of the idea, so the answer is A. In this lane the production release is a separate decision.

- [00:11:35](https://www.youtube.com/watch?v=JY5ktB31Evo&t=695) Integration on its own says nothing yet about when users get the change. Continuous delivery adds 1

- [00:11:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=703) promise: every passing change stays releasable, so the system is always ready for release. A person

- [00:11:52](https://www.youtube.com/watch?v=JY5ktB31Evo&t=712) decides when it goes to production. Continuous deployment goes 1 step further: every change

- [00:11:59](https://www.youtube.com/watch?v=JY5ktB31Evo&t=719) that passes the declared gates goes to production automatically, with no person choosing the time.

- [00:12:09](https://www.youtube.com/watch?v=JY5ktB31Evo&t=729) Read the last column. Same build, same checks, and 3 different production release decisions:

- [00:12:16](https://www.youtube.com/watch?v=JY5ktB31Evo&t=736) a separate one, a person, or the declared gates themselves. So the rule of this scene: describe

- [00:12:25](https://www.youtube.com/watch?v=JY5ktB31Evo&t=745) which decision is automated, rather than using continuous as a synonym for fast or safe. The

- [00:12:34](https://www.youtube.com/watch?v=JY5ktB31Evo&t=754) condition adds a person to the third lane. Build and checks stay automated, and a person decides

- [00:12:41](https://www.youtube.com/watch?v=JY5ktB31Evo&t=761) each production release. What is it now? Option A, still continuous deployment. Option B, continuous

- [00:12:50](https://www.youtube.com/watch?v=JY5ktB31Evo&t=770) delivery. Option C, no longer continuous at all. Pause the video for a moment and pick one. The

- [00:12:58](https://www.youtube.com/watch?v=JY5ktB31Evo&t=778) third lane now matches the second, so the answer is B: continuous delivery. Its production release

- [00:13:07](https://www.youtube.com/watch?v=JY5ktB31Evo&t=787) decision belongs to a person. And notice what stayed the same: build automation and verification

- [00:13:13](https://www.youtube.com/watch?v=JY5ktB31Evo&t=793) automation, the merge and check steps. Neither label says whether those checks are enough;

- [00:13:21](https://www.youtube.com/watch?v=JY5ktB31Evo&t=801) that depends on what each gate checks. Scene 1 showed what each gate checks. In practice,

- [00:13:29](https://www.youtube.com/watch?v=JY5ktB31Evo&t=809) tools such as GitHub Actions and GitLab CI run gates like these, and the practice is named by

- [00:13:36](https://www.youtube.com/watch?v=JY5ktB31Evo&t=816) the decisions it automates, not by the tool. Every gate so far looked at an artifact. Next,

- [00:13:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=823) the artifact itself: is the one in production the one that went through your checks? Scene 3:

- [00:13:53](https://www.youtube.com/watch?v=JY5ktB31Evo&t=833) is the artifact in production really the one you checked? Follow source revision r7, step by step,

- [00:14:00](https://www.youtube.com/watch?v=JY5ktB31Evo&t=840) into an artifact, and then on into test and production. Revision r7 was built with lock

- [00:14:07](https://www.youtube.com/watch?v=JY5ktB31Evo&t=847) L1 into A-101, with its digest. A-101 passed its checks in test, and production is still

- [00:14:16](https://www.youtube.com/watch?v=JY5ktB31Evo&t=856) waiting. Production is still a question mark for now. Each row holds 1 kind of evidence:

- [00:14:23](https://www.youtube.com/watch?v=JY5ktB31Evo&t=863) source revision, dependency inputs, test outcomes, artifact identity, configuration,

- [00:14:29](https://www.youtube.com/watch?v=JY5ktB31Evo&t=869) and secrets, which appear only as references. Production gets a fresh build of r7. Is it

- [00:14:35](https://www.youtube.com/watch?v=JY5ktB31Evo&t=875) the artifact you checked? Option A, yes, same source, same artifact. Option B, yes,

- [00:14:41](https://www.youtube.com/watch?v=JY5ktB31Evo&t=881) once that build passes. Option C, only if every build input matches. Pause the video and choose

- [00:14:48](https://www.youtube.com/watch?v=JY5ktB31Evo&t=888) now. Time passes. The rebuild runs later, with lock L2. Meanwhile, textenc 1.2 was published,

- [00:14:59](https://www.youtube.com/watch?v=JY5ktB31Evo&t=899) so the lock resolves it, not textenc 1.1. Same source revision, different bytes: A-103 reaches

- [00:15:09](https://www.youtube.com/watch?v=JY5ktB31Evo&t=909) production, its digest differs, and its test row says no checks ran. No one examined these bytes.

- [00:15:16](https://www.youtube.com/watch?v=JY5ktB31Evo&t=916) So the answer is C: only if every build input matches. 1 source can build different artifacts,

- [00:15:25](https://www.youtube.com/watch?v=JY5ktB31Evo&t=925) because resolved dependencies and other build inputs can change between runs. The fix is to

- [00:15:32](https://www.youtube.com/watch?v=JY5ktB31Evo&t=932) promote the recorded artifact. A-101 moves from test to production, and the digest matches in

- [00:15:39](https://www.youtube.com/watch?v=JY5ktB31Evo&t=939) both columns now. 2 kinds of evidence sit here. Provenance ties A-101 to r7, lock L1 and the

- [00:15:50](https://www.youtube.com/watch?v=JY5ktB31Evo&t=950) trusted release build. Test outcomes say how it behaves. Here is the principle: artifact identity

- [00:15:58](https://www.youtube.com/watch?v=JY5ktB31Evo&t=958) controls 1 source of uncertainty. Configuration and environment behavior still need evidence of

- [00:16:06](https://www.youtube.com/watch?v=JY5ktB31Evo&t=966) their own. So hold the artifact fixed. A-101 goes to production unchanged, but production sets the

- [00:16:15](https://www.youtube.com/watch?v=JY5ktB31Evo&t=975) AUTHZ_MODE setting to log-only. Bo asks to cancel B-001 in production. What happens? Option A,

- [00:16:24](https://www.youtube.com/watch?v=JY5ktB31Evo&t=984) it is allowed, and only logged. Option B, denied, because A-101 passed the matrix. Option C, denied,

- [00:16:32](https://www.youtube.com/watch?v=JY5ktB31Evo&t=992) because the digest matches. Pause here and make your call. Now compare. Identity matches:

- [00:16:40](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1000) A-101 in both columns. The configuration row differs: enforce in test, log-only in

- [00:16:49](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1009) production. Bo's cancel goes through with the same artifact, and Bo is user U-02 here. The check ran,

- [00:17:00](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1020) wrote authorization would deny into the log, and let it pass. The answer is A. Settings need their

- [00:17:07](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1027) own check before exposure: here, the AUTHZ_MODE setting must be enforce. Secrets stay references,

- [00:17:15](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1035) never their values, in both environments. Configuration can change behavior independently

- [00:17:22](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1042) of artifact identity, so it stays visible on every promotion. In short: ship what you checked, then

- [00:17:31](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1051) check its settings as well. 1 more input: who may publish. CH-02 came from an automated assistant,

- [00:17:39](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1059) and its checks run before anyone approves it. May that check run publish an artifact

- [00:17:45](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1065) or read release secrets? Option A, yes, it needs them to finish. Option B, no, it runs isolated,

- [00:17:54](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1074) without them. Option C, yes, once its checks pass. Now pause the video and decide: is it A,

- [00:18:02](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1082) B or C? There are 2 identities. The verification run may build in isolation and run the checks,

- [00:18:09](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1089) but it may not publish or read release secrets. The answer is B. Only the trusted release path may

- [00:18:18](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1098) promote an approved artifact, and production uses secret references at deploy time. That path never

- [00:18:26](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1106) builds from unreviewed source. Provenance binds the artifact digest to its expected producer.

- [00:18:34](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1114) The same A-101 from the trusted release build is accepted; from a verification run, it is rejected.

- [00:18:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1123) And a valid signature shows who produced A-101, and that it is unchanged since signing. Behavior

- [00:18:52](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1132) comes from the checks, and each dependency needs its own review. So identity is settled. In short,

- [00:19:00](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1140) ship what you checked, then check its settings too. Next, installing code and showing it to users

- [00:19:09](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1149) turn out to be 2 different moments. Scene 4: does deploying code show it to everyone? A-101 runs

- [00:19:19](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1159) on every server. The question is which of these users actually see its new path right now. A-101

- [00:19:26](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1166) is installed on all 3 servers. Its new path lets you rebook the same room for next week in 1 step.

- [00:19:34](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1174) Each circle in the grid stands for 5% of users. Does every user now see the new path? Option A,

- [00:19:42](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1182) yes, deployed means visible. Option B, yes, after the next restart. Option C, no, a switch decides

- [00:19:49](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1189) who sees it. Pause the video and pick 1 now. So, the split. Deployed: A-101 runs on all 3 servers.

- [00:19:59](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1199) Exposed: nobody, because the flag quick_rebook is off. That is option C. The matrix keeps deployment

- [00:20:07](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1207) and exposure apart. For now, the Who row is empty, and the rebooks failing row has no data yet.

- [00:20:15](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1215) Hidden is still deployed. The switched-off path still has an endpoint that needs its permission

- [00:20:23](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1223) check, and its code still runs in production. Now the flag opens the path for a labeled 5% cohort:

- [00:20:33](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1233) users who opted in to early features, mostly weekday daytime bookings. Bo opted in, and Ari

- [00:20:40](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1240) did not. In that cohort, 1 of 200 rebook attempts failed. That is 0.5%, comfortably under the limit,

- [00:20:49](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1249) which the rebooks failing row sets at 2%. The flag also carries a record. The booking team owns it.

- [00:20:59](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1259) Exposure goes to opt-in users first, then a random 50%, then everyone, and the outcome

- [00:21:06](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1266) to watch is the share of rebook attempts that fail. Its recovery condition: above 2% failing,

- [00:21:14](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1274) switch the flag off and then review it. Its retirement condition: remove the flag and the

- [00:21:20](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1280) old path 2 weeks after 100% exposure without any recovery. And the principle: separating deployment

- [00:21:28](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1288) from exposure can create additional decision points, provided the controls and observations

- [00:21:35](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1295) are trustworthy. In short, installing and showing are 2 steps. The cohort now grows from 5% to 50%,

- [00:21:45](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1305) with the same A-101. The opt-in cohort looked fine, at 0.5% failing. Is 50% now safe? Option A,

- [00:21:56](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1316) watch again, because others were never seen. Option B, yes, the 5% showed it works. Option C,

- [00:22:03](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1323) yes, the artifact is the same. Pause the video now, and choose. Here is the catch:

- [00:22:10](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1330) the opt-in users chose themselves. Never observed: evening bookings, recurring weekly bookings,

- [00:22:18](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1338) and users who never opt in. A small cohort is not automatically representative. Now the random

- [00:22:25](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1345) half. At 50%, 72 out of 2,400 rebook attempts fail: 3%, above the 2% limit. Most failures are

- [00:22:35](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1355) recurring weekly bookings, a workload the opt-in cohort barely had. The answer is A. So the cohort

- [00:22:42](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1362) is over the limit. What happens now? Option A, redeploy the previous artifact. Option B,

- [00:22:49](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1369) wait a week for more data. Option C, follow the flag's recovery condition. Pause and make

- [00:22:56](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1376) your choice. The record already decides. Switch quick_rebook off for everyone, and A-101 stays

- [00:23:05](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1385) deployed. Exposure ends while deployment stays. That was option C. And the code? No redeploy is

- [00:23:12](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1392) needed: the old path is already inside A-101. The booking team reviews the recurring booking

- [00:23:20](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1400) failures before any new exposure. A percentage alone would not have said what to do; the recovery

- [00:23:27](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1407) condition did. Next, a release that goes wrong after it has already changed things. Scene 5:

- [00:23:37](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1417) does going back to v1 undo what v2 did? Look at what v2 left behind before you choose a recovery.

- [00:23:48](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1428) v2 was deployed and wrote bookings with start and end fields. Then 300 records were written

- [00:23:56](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1436) in the new format, and 40 notification emails were sent. Then comes an incident:

- [00:24:04](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1444) the confirmation emails show the end time as the start time. They say booked, C101 at 11,

- [00:24:12](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1452) where they should say from 10 to 11. Does going back to v1 restore the world before v2? Option A,

- [00:24:19](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1459) yes, v1 is the previous artifact. Option B, no, records and sent emails stay. Option C, yes, after

- [00:24:27](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1467) a simple restart. Pause the video right here, and choose very carefully. Now the reveal. Stored

- [00:24:34](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1474) state first: v1 reads start and a duration_minutes field, but the 300 new records hold start and end,

- [00:24:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1483) so those bookings fail to load. External effects next. The 40 emails with the wrong time stay sent,

- [00:24:52](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1492) and no version change reaches an inbox. So the answer is B. So what would rollback

- [00:24:58](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1498) need? The recovery table names the prerequisite: rolling back needs v1 to read the new records,

- [00:25:07](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1507) and here that is not met. In 1 sentence: recovery must account for state, compatibility and external

- [00:25:16](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1516) effects, not only the application version. Data and sent messages stay behind. The same release,

- [00:25:25](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1525) prepared differently: v2 also writes the duration_minutes field that v1 reads. Can v1 take

- [00:25:34](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1534) over safely? Option A, records yes, sent emails no. Option B, completely, rollback restores all.

- [00:25:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1543) Option C, no, rollback is never safe. Pause the video, and choose before the reveal. Here is why.

- [00:25:51](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1551) v1 reads start and duration_minutes, and simply ignores end. It can serve all 300 records, so

- [00:26:00](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1560) the prerequisite now holds. With that, rollback is now feasible for the code and the records. The 40

- [00:26:10](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1570) sent emails still need correction notices, which makes A the right answer. Third condition. Now

- [00:26:19](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1579) no transition was prepared, so v1 cannot read the 300 new records. Rollback is unsafe. What restores

- [00:26:29](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1589) correct behavior? Option A, delete the 300 new records. Option B, roll back anyway and repair

- [00:26:37](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1597) later. Option C, a checked fix, plus corrections. Pause the video and choose. Forward correction:

- [00:26:46](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1606) v2.1 takes the email time from start, and it is checked on its recorded artifact before release.

- [00:26:54](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1614) The 300 records stay as written. Reconciliation: send 40 correction notices with the right time,

- [00:27:03](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1623) and mark each one sent. Recovery covered the version, the records and the whole inbox,

- [00:27:09](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1629) and that is why the answer is C. No magic rewind, just a checked fix and explicit corrections. Next,

- [00:27:18](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1638) how you count deployments without letting 1 number become the goal. Scene 6: do more deployments mean

- [00:27:28](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1648) better delivery? You will compute 5 measures from 10 deployment records, with the window and every

- [00:27:35](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1655) denominator in view. The window is 7 days, 1 service and 10 deployments. The 5 measures,

- [00:27:44](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1664) and their meanings, come from DORA: deployment frequency, change lead time, the change fail rate,

- [00:27:52](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1672) the deployment rework rate and failed deployment recovery time. Another team reports twice as many

- [00:27:59](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1679) deployments. Is its delivery better? Option A, yes, more deployments mean faster delivery. Option

- [00:28:06](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1686) B, compare all 5, with definitions. Option C, yes, if its fail rate is lower too. Pause the video,

- [00:28:13](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1693) take a moment and choose. Each row is 1 deployment record: its lead time in hours,

- [00:28:22](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1702) whether it failed and needed intervention, whether it was unplanned rework, and its

- [00:28:28](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1708) recovery time in minutes. Deployment frequency is 10 per 7 days, about 1.43 a day. Change lead

- [00:28:38](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1718) time is the median of the 10 lead times: 3 and 4 sit in the middle, so 3.5 hours. Now the 2 rates,

- [00:28:47](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1727) with different numerators. D03 and D08 failed and needed intervention: change fail rate, 2 of 10,

- [00:28:56](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1736) so 20% of deployments. D04 and D09 were unplanned deployments that repaired an incident: deployment

- [00:29:06](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1746) rework rate, also 20%. Same value, but different records and a different meaning. Failed deployment

- [00:29:14](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1754) recovery time uses only the 2 failed deployments, 15 and 25 minutes, so the median is 20. It says

- [00:29:23](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1763) nothing about the recovery time of other kinds of incidents. 5 results, side by side, with no

- [00:29:33](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1773) combined score and no target. They describe the service and its delivery system, never 1 person.

- [00:29:40](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1780) So the answer is B. These are simulated teaching values, not a real benchmark. What carries over

- [00:29:49](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1789) is this one idea: measures support improvement when their definitions and consequences remain

- [00:29:56](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1796) visible. A labeled variant: D07 is recorded as 3 bookkeeping deployments of the same change, D07a,

- [00:30:05](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1805) D07b and D07c. What improves, really? Option A, only the numbers, users get the same. Option B,

- [00:30:14](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1814) delivery, more often with fewer failures. Option C, nothing in the numbers changes. Pause,

- [00:30:21](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1821) and commit to one. The same change reaches users once, but the records count it 3 times. The

- [00:30:29](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1829) window now holds 12 deployments, and user value is unchanged. Frequency rises to 12, and both rates

- [00:30:39](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1839) fall to 16.7%. Median lead time moves from 3.5 to 4 hours. Yet users received exactly the same

- [00:30:47](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1847) change. Option A it is. An honest reading needs stable definitions, context and several measures

- [00:30:56](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1856) together, so never chase 1 number alone. Next, what happens after every gate has passed. Scene 7:

- [00:31:06](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1866) what happens when real traffic differs from the test workload? A-101 passed its checks, but real

- [00:31:14](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1874) traffic includes week-view searches: requests the checks never ran. The chain runs left to right:

- [00:31:20](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1880) requirements and capacity assumptions, checks on the test workload, release A-101, and production

- [00:31:28](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1888) observations. Below that sits the request mix the tests used. A search the tests never ran

- [00:31:36](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1896) turns out slow. What now? Option A, drop the earlier checks, they missed it. Option B, treat

- [00:31:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1903) the pipeline as broken. Option C, a new check and a revised assumption. Pause the video here

- [00:31:49](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1909) and choose. The test workload was 100% single-day searches. Production sends 70% single-day and 30%

- [00:31:59](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1919) week-view searches, and the test workload sent none of those. 1 step on: here is the slow path.

- [00:32:07](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1927) A week view reads 7 days for every room. Week-view responses take about 1.4 seconds, single days 0.2,

- [00:32:16](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1936) in this simulation. The observation flows back. A new load check includes week-view searches at 30%,

- [00:32:25](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1945) and the assumption that every search covers 1 day changes: about a third of searches cover a

- [00:32:32](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1952) whole week. So the answer is C. The earlier checks still hold for what they examined:

- [00:32:39](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1959) correct results for single-day searches. And the pipeline was never meant to predict everything. So

- [00:32:47](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1967) production feedback can refine the evidence model without making earlier checks pointless. Real

- [00:32:55](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1975) use teaches new checks; old ones still count. Now change only the mix. Same artifact, same settings,

- [00:33:05](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1985) just other requests. Which evidence separates code, configuration and demand? Option A,

- [00:33:11](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1991) the artifact digest alone. Option B, runs that change 1 factor. Option C, the same tests,

- [00:33:20](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2000) run again. Now pause and choose. Vary the workload only, and keep A-101 and the settings.

- [00:33:30](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2010) The slowdown follows the week-view share, so this is a demand effect. Then vary only the settings,

- [00:33:39](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2019) and then only the artifact. 3 runs, 1 changed factor each, tell code, configuration and demand

- [00:33:46](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2026) effects apart. That was option B, runs that change 1 factor. So 1 artifact can behave differently

- [00:33:54](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2034) under another load. Last scene: what a release decision still needs beyond green checks. Scene 8:

- [00:34:04](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2044) what does a release decision need beyond green checks? 1 short record for A-101,

- [00:34:11](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2051) built step by step: what it changes, what was checked, who is affected and how to recover.

- [00:34:18](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2058) Every check on A-101 passed. What else does the release decision need? Option A, users affected,

- [00:34:26](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2066) risks, how to recover. Option B, nothing, green means ready. Option C, the same checks,

- [00:34:33](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2073) run once more. Pause the video and choose. So, 1 step on, the record starts with what changes and

- [00:34:40](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2080) what was checked. A booking of exactly 120 minutes is accepted, and A-101 comes from r7 and lock L1,

- [00:34:50](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2090) with the focused and broader checks passed. 1 step on: who is affected? Everyone who books

- [00:34:57](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2097) a 120-minute slot. No stored format change, so the previous artifact reads every record. Known

- [00:35:04](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2104) limitation: week-view search load is not yet in the representative checks. And the last step:

- [00:35:11](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2111) how to watch and how to recover. All users at once, with quick_rebook still switched off. The

- [00:35:20](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2120) monitoring question here: are 120-minute requests confirmed, and 121-minute requests still rejected?

- [00:35:29](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2129) Recovery means redeploying the previous artifact, with nothing to migrate back. The decision:

- [00:35:36](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2136) ready for all users, because the risks and the way back are written down. The answer is A. Here

- [00:35:44](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2144) is the principle of this scene: release readiness is an evidence-based decision under stated risk,

- [00:35:52](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2152) not a decorative status badge. In short, ready means you know the risks and how to recover. Now

- [00:36:00](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2160) take away the safe recovery path. Same artifact, same checks, but the release also changes the

- [00:36:08](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2168) stored booking format, so rollback is no longer safe. What changes in the decision? Option A,

- [00:36:15](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2175) nothing, the tests are unchanged. Option B, more evidence, and a smaller first cohort. Option C,

- [00:36:23](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2183) release to all, and fix forward if needed. Pause and choose. 3 rows change: compatibility, the

- [00:36:33](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2193) exposure plan and the recovery plan. The checked artifact and its tests stay exactly as they were.

- [00:36:41](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2201) More evidence comes before exposure: a forward correction, checked and ready before release,

- [00:36:48](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2208) a compatibility check, and a stop condition for the first cohort. Decision: ready for a 5% cohort,

- [00:36:55](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2215) not yet for everyone. The answer is B. An approval never stands in for verification here;

- [00:37:02](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2222) the record adds evidence and narrows exposure. That completes the 8 scenes. The next page gathers

- [00:37:10](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2230) their principles and 6 checks. 8 principles, one per scene. Keep each result tied to its check

- [00:37:20](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2240) and the released change. Say which decision runs automatically. Ship what you checked, then check

- [00:37:26](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2246) its settings too. Installing and showing are 2 separate steps. Going back to old code leaves

- [00:37:33](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2253) stored data and sent messages behind. Count with clear definitions, real use teaches new checks,

- [00:37:40](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2260) and ready means you know the risks and exactly how to recover. Settle each answer first. Question

- [00:37:47](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2267) one: what separates continuous delivery from continuous deployment here? Have your answer

- [00:37:52](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2272) ready? Then let's open it. A releasable state with an explicit production decision, against automatic

- [00:37:59](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2279) production deployment of changes that pass the declared gates. Question 2: why keep configuration

- [00:38:06](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2286) visible when promoting 1 artifact? Decide first, then open it. Configuration can change behavior

- [00:38:13](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2293) independently of artifact identity, just as the log-only setting did earlier. Question 3:

- [00:38:21](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2301) what is the change fail rate in the ten-deployment fixture? Work it out, then open it. 2 of 10

- [00:38:29](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2309) deployments required immediate intervention, so the rate is 20%. Question 4: does a notification

- [00:38:36](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2316) already delivered disappear after code rollback? Yes or no? Let's see. No. External effects need

- [00:38:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2323) their own reconciliation or compensating behavior. Question 5: why can the same artifact require new

- [00:38:51](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2331) release evidence under different settings? Think about it, then open. Configuration,

- [00:38:57](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2337) identity, permissions and dependencies can change behavior, even when the artifact digest stays

- [00:39:03](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2343) fixed. The last check leaves room booking behind. A command-line release was tested from source,

- [00:39:11](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2351) but users download a separately rebuilt package. What connects their result to those checks? Pause

- [00:39:18](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2358) the video and decide. Identify the distributed artifact and its resolved build inputs. Promote

- [00:39:27](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2367) the verified package where possible, or verify the rebuilt artifact and the relevant environment.

- [00:39:33](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2373) Matching source alone leaves other inputs unsettled. Recognize this one? It is the trap of

- [00:39:41](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2381) scene 3, where r7 was rebuilt with a new lock, now in a different setting. The last page holds next

- [00:39:49](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2389) week's question, the terms and the sources. Week 11 starts from this question: which observation,

- [00:39:58](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2398) exactly, would help you distinguish the possible causes of a failure? Now, the service is in use,

- [00:40:05](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2405) and a symptom users see is separate from the evidence that explains it. 3 things carry forward:

- [00:40:12](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2412) A-101 in production, with its release record, then the quick_rebook flag and its user-outcome limit,

- [00:40:22](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2422) and the week-view searches with their new representative check. In practice, some examples

- [00:40:28](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2428) from 2026. GitHub Actions and GitLab CI run the gates. Container images built with Docker are

- [00:40:35](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2435) common release artifacts. Terraform or OpenTofu describe environments as code. And feature flags?

- [00:40:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2443) OpenFeature or Unleash control them. Each one is a dated example, and every decision in this lecture

- [00:40:51](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2451) stays the same, whichever of them you use. In the middle you find the terms of this week,

- [00:40:59](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2459) from continuous integration and gate to artifact, digest and lock, then exposure, rollback,

- [00:41:06](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2466) reconciliation and the 2 rates you computed. On the right are the 4 sources of this lecture:

- [00:41:15](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2475) the software engineering body of knowledge and the computing curricula final report. Then,

- [00:41:21](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2481) finally, the supply chain levels specification, and the current guide to delivery metrics from

- [00:41:28](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2488) DORA. So today you followed 1 change through its scoped gates, separated 3 continuous practices,

- [00:41:37](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2497) promoted the artifact you checked and checked its settings, and kept deployment apart from

- [00:41:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2503) user exposure. You recovered with stored state and sent emails in view, counted 5 measures with

- [00:41:50](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2510) their denominators, turned the week-view searches into a new check, and wrote a release record that

- [00:41:58](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2518) states its risks. Thank you for watching, and I will see you in the next lecture, week 11,

- [00:42:06](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2526) on reliability and observability, where a symptom finally meets its explanation.
