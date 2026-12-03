# Roll Back to v1? It Can't Read the 300 New Records | Software Engineering Full Course, Lecture 10

## Full tutorial link > https://www.youtube.com/watch?v=JY5ktB31Evo
## Written guide, chapter notes and full transcript > https://furkangozukara.com/videos/roll-back-to-v1-it-can-t-read-the-300-new-records-software/

[![Roll Back to v1? It Can't Read the 300 New Records | Software Engineering Full Course, Lecture 10](https://i.ytimg.com/vi_webp/JY5ktB31Evo/maxresdefault.webp)](https://www.youtube.com/watch?v=JY5ktB31Evo "Roll Back to v1? It Can't Read the 300 New Records | Software Engineering Full Course, Lecture 10")

<table><tr><td><b>🌐&nbsp;Website</b></td><td><a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/furkangozukara.com-Apps%2C%20Tutorials%20%26%20Courses-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="furkangozukara.com"></a></td></tr><tr><td><b>📺&nbsp;Watch&nbsp;&amp;&nbsp;join</b></td><td><a href="https://www.youtube.com/@SECourses"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&logo=youtube&logoColor=white" alt="SECourses on YouTube"></a> <a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-SECourses-F96854?style=for-the-badge&logo=patreon&logoColor=white" alt="SECourses on Patreon"></a> <a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/discord/772774097734074388?style=for-the-badge&label=Discord&logo=discord&logoColor=white&color=5865F2" alt="SECourses Discord"></a></td></tr><tr><td><b>🎓&nbsp;Udemy&nbsp;courses</b></td><td><a href="https://www.udemy.com/course/comfyui-complete-course-ai-image-generation-editing/?referralCode=A5E3ABF2CE7B485DA84E"><img src="https://img.shields.io/badge/Udemy-ComfyUI%20%26%20FLUX-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: ComfyUI & FLUX"></a> <a href="https://www.udemy.com/course/generative-ai-image-video-audio-swarmui/?referralCode=5CD89FCFD44030920A8F"><img src="https://img.shields.io/badge/Udemy-AI%20Video%20%26%20Image-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: AI Video & Image"></a> <a href="https://www.udemy.com/course/ai-video-upscaling-upscale-videos-photos-4k/?referralCode=E3A1D9E8D599D577605F"><img src="https://img.shields.io/badge/Udemy-AI%20Upscaling-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: AI Upscaling"></a> <a href="https://www.udemy.com/course/lora-training-ai-model-fine-tuning-train-your-own-ai/?referralCode=9147E67185C11E16ABE4"><img src="https://img.shields.io/badge/Udemy-LoRA%20Training-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: LoRA Training"></a></td></tr><tr><td><b>🔗&nbsp;Follow</b></td><td><a href="https://www.linkedin.com/in/furkangozukara/"><img src="https://img.shields.io/badge/LinkedIn-Furkan%20G%C3%B6z%C3%BCkara-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Furkan Gözükara on LinkedIn"></a> <a href="https://x.com/FurkanGozukara"><img src="https://img.shields.io/badge/X-@FurkanGozukara-000000?style=for-the-badge&logo=x&logoColor=white" alt="Furkan Gözükara on X"></a> <a href="https://medium.com/@furkangozukara"><img src="https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white" alt="Furkan Gözükara on Medium"></a> <a href="https://civitai.com/user/SECourses/articles"><img src="https://img.shields.io/badge/CivitAI-Articles-1971C2?style=for-the-badge&logo=civitai&logoColor=white" alt="SECourses on CivitAI"></a> <a href="https://www.deviantart.com/monstermmorpg"><img src="https://img.shields.io/badge/DeviantArt-Gallery-05CC47?style=for-the-badge&logo=deviantart&logoColor=white" alt="DeviantArt gallery"></a></td></tr><tr><td><b>☕&nbsp;Support</b></td><td><a href="https://www.buymeacoffee.com/DrFurkan"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-DrFurkan-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee"></a> <a href="https://hits.sh/github.com/FurkanGozukara/Stable-Diffusion/blob/main/Tutorials/Roll-Back-to-v1-It-Cant-Read-the-300-New-Records-Software-Engineering-Full-Course-Lecture-10.md"><img src="https://hits.sh/github.com/FurkanGozukara/Stable-Diffusion/blob/main/Tutorials/Roll-Back-to-v1-It-Cant-Read-the-300-New-Records-Software-Engineering-Full-Course-Lecture-10.md.svg?style=for-the-badge&label=Views&color=0EA5E9&labelColor=1F2937" alt="Page views"></a></td></tr></table>


Lecture 10 of the Software Engineering course. In Campus Rooms, a fictional room-booking service, release CH-01 shows a green badge: all seven gates passed. Is it ready for users? Eight interactive scenes follow one change to production and the evidence that must travel with it.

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


- [00:00:08](https://www.youtube.com/watch?v=JY5ktB31Evo&t=8) Greetings everyone, and welcome. This is week&nbsp; 10 of the Software Engineering course. Here&nbsp;&nbsp;

- [00:00:13](https://www.youtube.com/watch?v=JY5ktB31Evo&t=13) is a release request for CH-01, and its badge is&nbsp; bright green: all checks passed. CH-01 fixes the&nbsp;&nbsp;

- [00:00:23](https://www.youtube.com/watch?v=JY5ktB31Evo&t=23) R-02 boundary, so exactly 120 minutes should&nbsp; be allowed. The pipeline has finished and the&nbsp;&nbsp;

- [00:00:31](https://www.youtube.com/watch?v=JY5ktB31Evo&t=31) badge is green. Before trusting it, look at&nbsp; what stands behind the badge. Open the badge,&nbsp;&nbsp;

- [00:00:38](https://www.youtube.com/watch?v=JY5ktB31Evo&t=38) and 7 gates appear behind it: integration&nbsp; and build, 3 kinds of checks, then artifact&nbsp;&nbsp;

- [00:00:45](https://www.youtube.com/watch?v=JY5ktB31Evo&t=45) recording and the release decision. Every one of&nbsp; them is green. The artifact A-101 is recorded,&nbsp;&nbsp;

- [00:00:53](https://www.youtube.com/watch?v=JY5ktB31Evo&t=53) and the decision says ready. What do you still&nbsp; need to know before CH-01 reaches users? Pause&nbsp;&nbsp;

- [00:01:00](https://www.youtube.com/watch?v=JY5ktB31Evo&t=60) the video and write your answers down. The badge&nbsp; answers 1 question: did the listed checks pass on&nbsp;&nbsp;

- [00:01:09](https://www.youtube.com/watch?v=JY5ktB31Evo&t=69) what they examined? 3 more questions stay open,&nbsp; and scenes 3 and 5 answer them. Is the artifact&nbsp;&nbsp;

- [00:01:18](https://www.youtube.com/watch?v=JY5ktB31Evo&t=78) users get the one these checks examined? Which&nbsp; settings will production run it with? And if it&nbsp;&nbsp;

- [00:01:24](https://www.youtube.com/watch?v=JY5ktB31Evo&t=84) goes wrong after release, what can be undone?&nbsp; Your list leads to the question for today:&nbsp;&nbsp;

- [00:01:32](https://www.youtube.com/watch?v=JY5ktB31Evo&t=92) what evidence should travel with a change before&nbsp; it reaches users? A green badge is where that&nbsp;&nbsp;

- [00:01:40](https://www.youtube.com/watch?v=JY5ktB31Evo&t=100) question starts. To move between pages, use the&nbsp; arrow buttons at the top right of the deck. The&nbsp;&nbsp;

- [00:01:47](https://www.youtube.com/watch?v=JY5ktB31Evo&t=107) next page sets out what you will be able to do&nbsp; when we are done. Week 9 protected the rules&nbsp;&nbsp;

- [00:01:56](https://www.youtube.com/watch?v=JY5ktB31Evo&t=116) against untrusted requests and dependencies. Now&nbsp; you follow a change, and the evidence attached to&nbsp;&nbsp;

- [00:02:04](https://www.youtube.com/watch?v=JY5ktB31Evo&t=124) it, all the way through to its users. From week&nbsp; 9 you carry 3 things: the permission decision&nbsp;&nbsp;

- [00:02:12](https://www.youtube.com/watch?v=JY5ktB31Evo&t=132) with its matrix of cases, questions about where&nbsp; values come from, and the release inventory with&nbsp;&nbsp;

- [00:02:20](https://www.youtube.com/watch?v=JY5ktB31Evo&t=140) its provenance and signature. By the end you&nbsp; will explain continuous integration, delivery&nbsp;&nbsp;

- [00:02:27](https://www.youtube.com/watch?v=JY5ktB31Evo&t=147) and deployment without tying them to a vendor,&nbsp; and say which evidence a release gate gives you,&nbsp;&nbsp;

- [00:02:34](https://www.youtube.com/watch?v=JY5ktB31Evo&t=154) and where its view ends. You'll explain why the&nbsp; tested artifact, and the production artifact,&nbsp;&nbsp;

- [00:02:42](https://www.youtube.com/watch?v=JY5ktB31Evo&t=162) must be clearly linked; compare deployment, user&nbsp; exposure, rollback and forward recovery; and read&nbsp;&nbsp;

- [00:02:48](https://www.youtube.com/watch?v=JY5ktB31Evo&t=168) a small, balanced set of delivery measures, each&nbsp; with explicit denominators. The case is the same.&nbsp;&nbsp;

- [00:02:57](https://www.youtube.com/watch?v=JY5ktB31Evo&t=177) Ari is U-01, Bo is U-02, and booking B-001 belongs&nbsp; to Ari: room C101, confirmed, from 10 until 11.&nbsp;&nbsp;

- [00:03:08](https://www.youtube.com/watch?v=JY5ktB31Evo&t=188) 2 rules matter today. R-02: a booking lasts 30&nbsp; through 120 minutes, both included. R-03: you can&nbsp;&nbsp;

- [00:03:19](https://www.youtube.com/watch?v=JY5ktB31Evo&t=199) cancel your own future confirmed booking. Every&nbsp; change, artifact, setting and delivery record here&nbsp;&nbsp;

- [00:03:27](https://www.youtube.com/watch?v=JY5ktB31Evo&t=207) is simulated, with no real delivery platform or&nbsp; team involved. Let's send the first change through&nbsp;&nbsp;

- [00:03:34](https://www.youtube.com/watch?v=JY5ktB31Evo&t=214) the gates. Scene one: which gate stops a wrong&nbsp; change? Follow 1 change through 7 gates, and keep&nbsp;&nbsp;

- [00:03:44](https://www.youtube.com/watch?v=JY5ktB31Evo&t=224) every result attached to the change it checked. 7&nbsp; gates, from left to right. Integration merges into&nbsp;&nbsp;

- [00:03:53](https://www.youtube.com/watch?v=JY5ktB31Evo&t=233) the shared main line, build compiles and packages&nbsp; from locked inputs, then come the static checks,&nbsp;&nbsp;

- [00:04:01](https://www.youtube.com/watch?v=JY5ktB31Evo&t=241) the focused checks and the broader checks.&nbsp; Under each gate is what it observes. Focused&nbsp;&nbsp;

- [00:04:06](https://www.youtube.com/watch?v=JY5ktB31Evo&t=246) checks try 6 R-02 cases, from 29 to 121 minutes.&nbsp; Broader checks run booking flows and the R-03&nbsp;&nbsp;

- [00:04:16](https://www.youtube.com/watch?v=JY5ktB31Evo&t=256) cancellation matrix. Artifact recording stores the&nbsp; checked artifact and its identity, and the release&nbsp;&nbsp;

- [00:04:25](https://www.youtube.com/watch?v=JY5ktB31Evo&t=265) decision asks whether that recorded artifact may&nbsp; reach users. Below are the change and its evidence&nbsp;&nbsp;

- [00:04:33](https://www.youtube.com/watch?v=JY5ktB31Evo&t=273) table, still empty. Here is revision one of CH-01:&nbsp; line 2 says minutes less than 120, so a booking of&nbsp;&nbsp;

- [00:04:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=283) exactly 120 minutes is refused. Which gate stops&nbsp; this revision? Option A, static checks, because a&nbsp;&nbsp;

- [00:04:51](https://www.youtube.com/watch?v=JY5ktB31Evo&t=291) linter flags it. Option B, focused checks, because&nbsp; case 120 fails. Option C, the release decision,&nbsp;&nbsp;

- [00:04:59](https://www.youtube.com/watch?v=JY5ktB31Evo&t=299) because a reviewer catches it. Pause the&nbsp; video, think about what each gate can see,&nbsp;&nbsp;

- [00:05:04](https://www.youtube.com/watch?v=JY5ktB31Evo&t=304) and choose. Each press of the Step button at the&nbsp; top right moves the demonstration forward 1 state,&nbsp;&nbsp;

- [00:05:13](https://www.youtube.com/watch?v=JY5ktB31Evo&t=313) and Back returns one. First, integration and&nbsp; build pass: the change merges, and it packages&nbsp;&nbsp;

- [00:05:20](https://www.youtube.com/watch?v=JY5ktB31Evo&t=320) from locked inputs. Static checks pass too. Their&nbsp; scope is configured properties only: unused code,&nbsp;&nbsp;

- [00:05:29](https://www.youtube.com/watch?v=JY5ktB31Evo&t=329) type mismatches, known insecure patterns.&nbsp; Nobody gave them R-02, so a wrong boundary&nbsp;&nbsp;

- [00:05:35](https://www.youtube.com/watch?v=JY5ktB31Evo&t=335) looks perfectly normal to them. Specialized&nbsp; static analysis can check richer properties once&nbsp;&nbsp;

- [00:05:42](https://www.youtube.com/watch?v=JY5ktB31Evo&t=342) you supply them. A generic check need not reject&nbsp; minutes less than 120. The independent boundary&nbsp;&nbsp;

- [00:05:50](https://www.youtube.com/watch?v=JY5ktB31Evo&t=350) check handles exactly that case. Now the focused&nbsp; checks run their 6 cases, and case 120 fails:&nbsp;&nbsp;

- [00:06:00](https://www.youtube.com/watch?v=JY5ktB31Evo&t=360) R-02 accepts 30 through 120. The answer is B, and&nbsp; the change stops right here. Look at the rest of&nbsp;&nbsp;

- [00:06:09](https://www.youtube.com/watch?v=JY5ktB31Evo&t=369) the table: broader checks, artifact recording and&nbsp; the release decision were never reached. The token&nbsp;&nbsp;

- [00:06:17](https://www.youtube.com/watch?v=JY5ktB31Evo&t=377) cannot advance just because an animation could&nbsp; move it on. Revision 2 writes minutes less than&nbsp;&nbsp;

- [00:06:25](https://www.youtube.com/watch?v=JY5ktB31Evo&t=385) or equal to 120. The 7 gates run again, every one&nbsp; passes, and A-101 is recorded, with the decision&nbsp;&nbsp;

- [00:06:35](https://www.youtube.com/watch?v=JY5ktB31Evo&t=395) ready. The table now holds both trails side&nbsp; by side. Revision 1 stopped at focused checks,&nbsp;&nbsp;

- [00:06:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=403) and revision 2 passed every gate, up to a ready&nbsp; release decision. Each result stays attached:&nbsp;&nbsp;

- [00:06:51](https://www.youtube.com/watch?v=JY5ktB31Evo&t=411) the claim R-02, 6 duration cases, their pass,&nbsp; and the artifact A-101. That chain is what a&nbsp;&nbsp;

- [00:06:59](https://www.youtube.com/watch?v=JY5ktB31Evo&t=419) release decision reads. The principle: automation&nbsp; should preserve the connection between a claim,&nbsp;&nbsp;

- [00:07:09](https://www.youtube.com/watch?v=JY5ktB31Evo&t=429) a check, its result, and the change being&nbsp; released. On the right, each condition preset&nbsp;&nbsp;

- [00:07:17](https://www.youtube.com/watch?v=JY5ktB31Evo&t=437) changes 1 thing. Choose CH-02: it keeps the&nbsp; boundary fix and also changes the cancel check,&nbsp;&nbsp;

- [00:07:26](https://www.youtube.com/watch?v=JY5ktB31Evo&t=446) and an automated assistant proposed this one.&nbsp; Look at its cancel check. It tests sign in, a&nbsp;&nbsp;

- [00:07:33](https://www.youtube.com/watch?v=JY5ktB31Evo&t=453) cancelled booking and the start time, then returns&nbsp; allowed. Nothing in it asks who owns the booking.&nbsp;&nbsp;

- [00:07:41](https://www.youtube.com/watch?v=JY5ktB31Evo&t=461) CH-02 lets U-02 cancel B-001. Which gate stops&nbsp; it? Option A, focused checks, as before. Option B,&nbsp;&nbsp;

- [00:07:52](https://www.youtube.com/watch?v=JY5ktB31Evo&t=472) static checks scan the assistant's code. Option&nbsp; C, broader checks: the cancel matrix. Pause and&nbsp;&nbsp;

- [00:07:57](https://www.youtube.com/watch?v=JY5ktB31Evo&t=477) decide now. The assistant's change takes the same&nbsp; path. Integration, build and static checks pass,&nbsp;&nbsp;

- [00:08:05](https://www.youtube.com/watch?v=JY5ktB31Evo&t=485) and who proposed a change makes no difference to&nbsp; the gates it meets. Focused checks pass as well:&nbsp;&nbsp;

- [00:08:14](https://www.youtube.com/watch?v=JY5ktB31Evo&t=494) the boundary is fixed. Their scope is R-02, so&nbsp; this pass says nothing about who may cancel.&nbsp;&nbsp;

- [00:08:22](https://www.youtube.com/watch?v=JY5ktB31Evo&t=502) Then the broader checks run the R-03 matrix,&nbsp; and 1 row fails: another user is allowed,&nbsp;&nbsp;

- [00:08:30](https://www.youtube.com/watch?v=JY5ktB31Evo&t=510) where the matrix expects denied. So the answer&nbsp; is C. Everything after follows from that stop.&nbsp;&nbsp;

- [00:08:38](https://www.youtube.com/watch?v=JY5ktB31Evo&t=518) A-102 is not released, and the release decision&nbsp; is blocked, so Bo never gets the chance to cancel&nbsp;&nbsp;

- [00:08:46](https://www.youtube.com/watch?v=JY5ktB31Evo&t=526) Ari's booking. Compare the 2 trails side by&nbsp; side: CH-02 and CH-01 part ways at the broader&nbsp;&nbsp;

- [00:08:55](https://www.youtube.com/watch?v=JY5ktB31Evo&t=535) checks. Proposing a change and passing a gate&nbsp; are different authorities, and week 13 returns&nbsp;&nbsp;

- [00:09:02](https://www.youtube.com/watch?v=JY5ktB31Evo&t=542) to this. Keep CH-02 in mind. In a labeled variant,&nbsp; its broader checks move to a nightly run after the&nbsp;&nbsp;

- [00:09:11](https://www.youtube.com/watch?v=JY5ktB31Evo&t=551) release decision. What happens to CH-02 then?&nbsp; Option A, blocked at broader checks, as before.&nbsp;&nbsp;

- [00:09:19](https://www.youtube.com/watch?v=JY5ktB31Evo&t=559) Option B, blocked at focused checks. Option C,&nbsp; A-102 reaches users first. Pause and lock in your&nbsp;&nbsp;

- [00:09:28](https://www.youtube.com/watch?v=JY5ktB31Evo&t=568) answer. 1 more step. Every gate before the release&nbsp; decision passes. A-102 is recorded and released,&nbsp;&nbsp;

- [00:09:38](https://www.youtube.com/watch?v=JY5ktB31Evo&t=578) and broader checks have yet to run. Then the&nbsp; nightly run comes, after release. The matrix&nbsp;&nbsp;

- [00:09:44](https://www.youtube.com/watch?v=JY5ktB31Evo&t=584) fails: U-02 may cancel B-001. A-102 reached users&nbsp; first: option C. Place a check before the decision&nbsp;&nbsp;

- [00:09:56](https://www.youtube.com/watch?v=JY5ktB31Evo&t=596) it protects. The authorization matrix guards&nbsp; what users can do, so it belongs before release;&nbsp;&nbsp;

- [00:10:03](https://www.youtube.com/watch?v=JY5ktB31Evo&t=603) slower checks with less at stake can run later.&nbsp; So gate placement follows risk and the feedback&nbsp;&nbsp;

- [00:10:10](https://www.youtube.com/watch?v=JY5ktB31Evo&t=610) you need. The variant ends here, and the broader&nbsp; checks go back before the release decision. The&nbsp;&nbsp;

- [00:10:19](https://www.youtube.com/watch?v=JY5ktB31Evo&t=619) principle holds: keep each result tied to&nbsp; its check and to the released change. Next,&nbsp;&nbsp;

- [00:10:26](https://www.youtube.com/watch?v=JY5ktB31Evo&t=626) what the word continuous actually automates.&nbsp; Scene 2: what does continuous actually automate? 3&nbsp;&nbsp;

- [00:10:35](https://www.youtube.com/watch?v=JY5ktB31Evo&t=635) practices share 1 build and 1 set of checks. Find&nbsp; the production release decision in each. 3 lanes:&nbsp;&nbsp;

- [00:10:44](https://www.youtube.com/watch?v=JY5ktB31Evo&t=644) continuous integration, continuous delivery&nbsp; and continuous deployment. Above them sits a&nbsp;&nbsp;

- [00:10:50](https://www.youtube.com/watch?v=JY5ktB31Evo&t=650) common short answer that you have probably heard&nbsp; before: tests run automatically on every push. Is&nbsp;&nbsp;

- [00:10:58](https://www.youtube.com/watch?v=JY5ktB31Evo&t=658) running tests automatically the whole meaning&nbsp; of continuous integration? Option A, no, small&nbsp;&nbsp;

- [00:11:04](https://www.youtube.com/watch?v=JY5ktB31Evo&t=664) changes also merge often. Option B, yes, tests&nbsp; on every push are enough. Option C, yes, as long&nbsp;&nbsp;

- [00:11:11](https://www.youtube.com/watch?v=JY5ktB31Evo&t=671) as all tests run fast. Pause the video now, and&nbsp; choose one. Continuous integration first: small&nbsp;&nbsp;

- [00:11:19](https://www.youtube.com/watch?v=JY5ktB31Evo&t=679) changes merge into shared work often, and every&nbsp; merge is built and checked. Frequent merging is&nbsp;&nbsp;

- [00:11:26](https://www.youtube.com/watch?v=JY5ktB31Evo&t=686) half of the idea, so the answer is A. In this lane&nbsp; the production release is a separate decision.&nbsp;&nbsp;

- [00:11:35](https://www.youtube.com/watch?v=JY5ktB31Evo&t=695) Integration on its own says nothing yet about when&nbsp; users get the change. Continuous delivery adds 1&nbsp;&nbsp;

- [00:11:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=703) promise: every passing change stays releasable, so&nbsp; the system is always ready for release. A person&nbsp;&nbsp;

- [00:11:52](https://www.youtube.com/watch?v=JY5ktB31Evo&t=712) decides when it goes to production. Continuous&nbsp; deployment goes 1 step further: every change&nbsp;&nbsp;

- [00:11:59](https://www.youtube.com/watch?v=JY5ktB31Evo&t=719) that passes the declared gates goes to production&nbsp; automatically, with no person choosing the time.&nbsp;&nbsp;

- [00:12:09](https://www.youtube.com/watch?v=JY5ktB31Evo&t=729) Read the last column. Same build, same checks,&nbsp; and 3 different production release decisions:&nbsp;&nbsp;

- [00:12:16](https://www.youtube.com/watch?v=JY5ktB31Evo&t=736) a separate one, a person, or the declared gates&nbsp; themselves. So the rule of this scene: describe&nbsp;&nbsp;

- [00:12:25](https://www.youtube.com/watch?v=JY5ktB31Evo&t=745) which decision is automated, rather than using&nbsp; continuous as a synonym for fast or safe. The&nbsp;&nbsp;

- [00:12:34](https://www.youtube.com/watch?v=JY5ktB31Evo&t=754) condition adds a person to the third lane. Build&nbsp; and checks stay automated, and a person decides&nbsp;&nbsp;

- [00:12:41](https://www.youtube.com/watch?v=JY5ktB31Evo&t=761) each production release. What is it now? Option A,&nbsp; still continuous deployment. Option B, continuous&nbsp;&nbsp;

- [00:12:50](https://www.youtube.com/watch?v=JY5ktB31Evo&t=770) delivery. Option C, no longer continuous at all.&nbsp; Pause the video for a moment and pick one. The&nbsp;&nbsp;

- [00:12:58](https://www.youtube.com/watch?v=JY5ktB31Evo&t=778) third lane now matches the second, so the answer&nbsp; is B: continuous delivery. Its production release&nbsp;&nbsp;

- [00:13:07](https://www.youtube.com/watch?v=JY5ktB31Evo&t=787) decision belongs to a person. And notice what&nbsp; stayed the same: build automation and verification&nbsp;&nbsp;

- [00:13:13](https://www.youtube.com/watch?v=JY5ktB31Evo&t=793) automation, the merge and check steps. Neither&nbsp; label says whether those checks are enough;&nbsp;&nbsp;

- [00:13:21](https://www.youtube.com/watch?v=JY5ktB31Evo&t=801) that depends on what each gate checks. Scene&nbsp; 1 showed what each gate checks. In practice,&nbsp;&nbsp;

- [00:13:29](https://www.youtube.com/watch?v=JY5ktB31Evo&t=809) tools such as GitHub Actions and GitLab CI run&nbsp; gates like these, and the practice is named by&nbsp;&nbsp;

- [00:13:36](https://www.youtube.com/watch?v=JY5ktB31Evo&t=816) the decisions it automates, not by the tool.&nbsp; Every gate so far looked at an artifact. Next,&nbsp;&nbsp;

- [00:13:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=823) the artifact itself: is the one in production&nbsp; the one that went through your checks? Scene 3:&nbsp;&nbsp;

- [00:13:53](https://www.youtube.com/watch?v=JY5ktB31Evo&t=833) is the artifact in production really the one you&nbsp; checked? Follow source revision r7, step by step,&nbsp;&nbsp;

- [00:14:00](https://www.youtube.com/watch?v=JY5ktB31Evo&t=840) into an artifact, and then on into test and&nbsp; production. Revision r7 was built with lock&nbsp;&nbsp;

- [00:14:07](https://www.youtube.com/watch?v=JY5ktB31Evo&t=847) L1 into A-101, with its digest. A-101 passed&nbsp; its checks in test, and production is still&nbsp;&nbsp;

- [00:14:16](https://www.youtube.com/watch?v=JY5ktB31Evo&t=856) waiting. Production is still a question mark&nbsp; for now. Each row holds 1 kind of evidence:&nbsp;&nbsp;

- [00:14:23](https://www.youtube.com/watch?v=JY5ktB31Evo&t=863) source revision, dependency inputs, test&nbsp; outcomes, artifact identity, configuration,&nbsp;&nbsp;

- [00:14:29](https://www.youtube.com/watch?v=JY5ktB31Evo&t=869) and secrets, which appear only as references.&nbsp; Production gets a fresh build of r7. Is it&nbsp;&nbsp;

- [00:14:35](https://www.youtube.com/watch?v=JY5ktB31Evo&t=875) the artifact you checked? Option A, yes,&nbsp; same source, same artifact. Option B, yes,&nbsp;&nbsp;

- [00:14:41](https://www.youtube.com/watch?v=JY5ktB31Evo&t=881) once that build passes. Option C, only if every&nbsp; build input matches. Pause the video and choose&nbsp;&nbsp;

- [00:14:48](https://www.youtube.com/watch?v=JY5ktB31Evo&t=888) now. Time passes. The rebuild runs later, with&nbsp; lock L2. Meanwhile, textenc 1.2 was published,&nbsp;&nbsp;

- [00:14:59](https://www.youtube.com/watch?v=JY5ktB31Evo&t=899) so the lock resolves it, not textenc 1.1. Same&nbsp; source revision, different bytes: A-103 reaches&nbsp;&nbsp;

- [00:15:09](https://www.youtube.com/watch?v=JY5ktB31Evo&t=909) production, its digest differs, and its test row&nbsp; says no checks ran. No one examined these bytes.&nbsp;&nbsp;

- [00:15:16](https://www.youtube.com/watch?v=JY5ktB31Evo&t=916) So the answer is C: only if every build input&nbsp; matches. 1 source can build different artifacts,&nbsp;&nbsp;

- [00:15:25](https://www.youtube.com/watch?v=JY5ktB31Evo&t=925) because resolved dependencies and other build&nbsp; inputs can change between runs. The fix is to&nbsp;&nbsp;

- [00:15:32](https://www.youtube.com/watch?v=JY5ktB31Evo&t=932) promote the recorded artifact. A-101 moves from&nbsp; test to production, and the digest matches in&nbsp;&nbsp;

- [00:15:39](https://www.youtube.com/watch?v=JY5ktB31Evo&t=939) both columns now. 2 kinds of evidence sit here.&nbsp; Provenance ties A-101 to r7, lock L1 and the&nbsp;&nbsp;

- [00:15:50](https://www.youtube.com/watch?v=JY5ktB31Evo&t=950) trusted release build. Test outcomes say how it&nbsp; behaves. Here is the principle: artifact identity&nbsp;&nbsp;

- [00:15:58](https://www.youtube.com/watch?v=JY5ktB31Evo&t=958) controls 1 source of uncertainty. Configuration&nbsp; and environment behavior still need evidence of&nbsp;&nbsp;

- [00:16:06](https://www.youtube.com/watch?v=JY5ktB31Evo&t=966) their own. So hold the artifact fixed. A-101 goes&nbsp; to production unchanged, but production sets the&nbsp;&nbsp;

- [00:16:15](https://www.youtube.com/watch?v=JY5ktB31Evo&t=975) AUTHZ_MODE setting to log-only. Bo asks to cancel&nbsp; B-001 in production. What happens? Option A,&nbsp;&nbsp;

- [00:16:24](https://www.youtube.com/watch?v=JY5ktB31Evo&t=984) it is allowed, and only logged. Option B, denied,&nbsp; because A-101 passed the matrix. Option C, denied,&nbsp;&nbsp;

- [00:16:32](https://www.youtube.com/watch?v=JY5ktB31Evo&t=992) because the digest matches. Pause here and&nbsp; make your call. Now compare. Identity matches:&nbsp;&nbsp;

- [00:16:40](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1000) A-101 in both columns. The configuration&nbsp; row differs: enforce in test, log-only in&nbsp;&nbsp;

- [00:16:49](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1009) production. Bo's cancel goes through with the same&nbsp; artifact, and Bo is user U-02 here. The check ran,&nbsp;&nbsp;

- [00:17:00](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1020) wrote authorization would deny into the log, and&nbsp; let it pass. The answer is A. Settings need their&nbsp;&nbsp;

- [00:17:07](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1027) own check before exposure: here, the AUTHZ_MODE&nbsp; setting must be enforce. Secrets stay references,&nbsp;&nbsp;

- [00:17:15](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1035) never their values, in both environments.&nbsp; Configuration can change behavior independently&nbsp;&nbsp;

- [00:17:22](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1042) of artifact identity, so it stays visible on every&nbsp; promotion. In short: ship what you checked, then&nbsp;&nbsp;

- [00:17:31](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1051) check its settings as well. 1 more input: who may&nbsp; publish. CH-02 came from an automated assistant,&nbsp;&nbsp;

- [00:17:39](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1059) and its checks run before anyone approves&nbsp; it. May that check run publish an artifact&nbsp;&nbsp;

- [00:17:45](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1065) or read release secrets? Option A, yes, it needs&nbsp; them to finish. Option B, no, it runs isolated,&nbsp;&nbsp;

- [00:17:54](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1074) without them. Option C, yes, once its checks&nbsp; pass. Now pause the video and decide: is it A,&nbsp;&nbsp;

- [00:18:02](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1082) B or C? There are 2 identities. The verification&nbsp; run may build in isolation and run the checks,&nbsp;&nbsp;

- [00:18:09](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1089) but it may not publish or read release secrets.&nbsp; The answer is B. Only the trusted release path may&nbsp;&nbsp;

- [00:18:18](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1098) promote an approved artifact, and production uses&nbsp; secret references at deploy time. That path never&nbsp;&nbsp;

- [00:18:26](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1106) builds from unreviewed source. Provenance binds&nbsp; the artifact digest to its expected producer.&nbsp;&nbsp;

- [00:18:34](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1114) The same A-101 from the trusted release build is&nbsp; accepted; from a verification run, it is rejected.&nbsp;&nbsp;

- [00:18:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1123) And a valid signature shows who produced A-101,&nbsp; and that it is unchanged since signing. Behavior&nbsp;&nbsp;

- [00:18:52](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1132) comes from the checks, and each dependency needs&nbsp; its own review. So identity is settled. In short,&nbsp;&nbsp;

- [00:19:00](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1140) ship what you checked, then check its settings&nbsp; too. Next, installing code and showing it to users&nbsp;&nbsp;

- [00:19:09](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1149) turn out to be 2 different moments. Scene 4: does&nbsp; deploying code show it to everyone? A-101 runs&nbsp;&nbsp;

- [00:19:19](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1159) on every server. The question is which of these&nbsp; users actually see its new path right now. A-101&nbsp;&nbsp;

- [00:19:26](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1166) is installed on all 3 servers. Its new path lets&nbsp; you rebook the same room for next week in 1 step.&nbsp;&nbsp;

- [00:19:34](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1174) Each circle in the grid stands for 5% of users.&nbsp; Does every user now see the new path? Option A,&nbsp;&nbsp;

- [00:19:42](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1182) yes, deployed means visible. Option B, yes, after&nbsp; the next restart. Option C, no, a switch decides&nbsp;&nbsp;

- [00:19:49](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1189) who sees it. Pause the video and pick 1 now. So,&nbsp; the split. Deployed: A-101 runs on all 3 servers.&nbsp;&nbsp;

- [00:19:59](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1199) Exposed: nobody, because the flag quick_rebook is&nbsp; off. That is option C. The matrix keeps deployment&nbsp;&nbsp;

- [00:20:07](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1207) and exposure apart. For now, the Who row is empty,&nbsp; and the rebooks failing row has no data yet.&nbsp;&nbsp;

- [00:20:15](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1215) Hidden is still deployed. The switched-off path&nbsp; still has an endpoint that needs its permission&nbsp;&nbsp;

- [00:20:23](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1223) check, and its code still runs in production. Now&nbsp; the flag opens the path for a labeled 5% cohort:&nbsp;&nbsp;

- [00:20:33](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1233) users who opted in to early features, mostly&nbsp; weekday daytime bookings. Bo opted in, and Ari&nbsp;&nbsp;

- [00:20:40](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1240) did not. In that cohort, 1 of 200 rebook attempts&nbsp; failed. That is 0.5%, comfortably under the limit,&nbsp;&nbsp;

- [00:20:49](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1249) which the rebooks failing row sets at 2%. The flag&nbsp; also carries a record. The booking team owns it.&nbsp;&nbsp;

- [00:20:59](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1259) Exposure goes to opt-in users first, then a&nbsp; random 50%, then everyone, and the outcome&nbsp;&nbsp;

- [00:21:06](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1266) to watch is the share of rebook attempts that&nbsp; fail. Its recovery condition: above 2% failing,&nbsp;&nbsp;

- [00:21:14](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1274) switch the flag off and then review it. Its&nbsp; retirement condition: remove the flag and the&nbsp;&nbsp;

- [00:21:20](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1280) old path 2 weeks after 100% exposure without any&nbsp; recovery. And the principle: separating deployment&nbsp;&nbsp;

- [00:21:28](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1288) from exposure can create additional decision&nbsp; points, provided the controls and observations&nbsp;&nbsp;

- [00:21:35](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1295) are trustworthy. In short, installing and showing&nbsp; are 2 steps. The cohort now grows from 5% to 50%,&nbsp;&nbsp;

- [00:21:45](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1305) with the same A-101. The opt-in cohort looked&nbsp; fine, at 0.5% failing. Is 50% now safe? Option A,&nbsp;&nbsp;

- [00:21:56](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1316) watch again, because others were never seen.&nbsp; Option B, yes, the 5% showed it works. Option C,&nbsp;&nbsp;

- [00:22:03](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1323) yes, the artifact is the same. Pause the&nbsp; video now, and choose. Here is the catch:&nbsp;&nbsp;

- [00:22:10](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1330) the opt-in users chose themselves. Never observed:&nbsp; evening bookings, recurring weekly bookings,&nbsp;&nbsp;

- [00:22:18](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1338) and users who never opt in. A small cohort is&nbsp; not automatically representative. Now the random&nbsp;&nbsp;

- [00:22:25](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1345) half. At 50%, 72 out of 2,400 rebook attempts&nbsp; fail: 3%, above the 2% limit. Most failures are&nbsp;&nbsp;

- [00:22:35](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1355) recurring weekly bookings, a workload the opt-in&nbsp; cohort barely had. The answer is A. So the cohort&nbsp;&nbsp;

- [00:22:42](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1362) is over the limit. What happens now? Option&nbsp; A, redeploy the previous artifact. Option B,&nbsp;&nbsp;

- [00:22:49](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1369) wait a week for more data. Option C, follow&nbsp; the flag's recovery condition. Pause and make&nbsp;&nbsp;

- [00:22:56](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1376) your choice. The record already decides. Switch&nbsp; quick_rebook off for everyone, and A-101 stays&nbsp;&nbsp;

- [00:23:05](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1385) deployed. Exposure ends while deployment stays.&nbsp; That was option C. And the code? No redeploy is&nbsp;&nbsp;

- [00:23:12](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1392) needed: the old path is already inside A-101.&nbsp; The booking team reviews the recurring booking&nbsp;&nbsp;

- [00:23:20](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1400) failures before any new exposure. A percentage&nbsp; alone would not have said what to do; the recovery&nbsp;&nbsp;

- [00:23:27](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1407) condition did. Next, a release that goes wrong&nbsp; after it has already changed things. Scene 5:&nbsp;&nbsp;

- [00:23:37](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1417) does going back to v1 undo what v2 did? Look at&nbsp; what v2 left behind before you choose a recovery.&nbsp;&nbsp;

- [00:23:48](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1428) v2 was deployed and wrote bookings with start&nbsp; and end fields. Then 300 records were written&nbsp;&nbsp;

- [00:23:56](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1436) in the new format, and 40 notification&nbsp; emails were sent. Then comes an incident:&nbsp;&nbsp;

- [00:24:04](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1444) the confirmation emails show the end time as&nbsp; the start time. They say booked, C101 at 11,&nbsp;&nbsp;

- [00:24:12](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1452) where they should say from 10 to 11. Does going&nbsp; back to v1 restore the world before v2? Option A,&nbsp;&nbsp;

- [00:24:19](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1459) yes, v1 is the previous artifact. Option B, no,&nbsp; records and sent emails stay. Option C, yes, after&nbsp;&nbsp;

- [00:24:27](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1467) a simple restart. Pause the video right here,&nbsp; and choose very carefully. Now the reveal. Stored&nbsp;&nbsp;

- [00:24:34](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1474) state first: v1 reads start and a duration_minutes&nbsp; field, but the 300 new records hold start and end,&nbsp;&nbsp;

- [00:24:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1483) so those bookings fail to load. External effects&nbsp; next. The 40 emails with the wrong time stay sent,&nbsp;&nbsp;

- [00:24:52](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1492) and no version change reaches an inbox.&nbsp; So the answer is B. So what would rollback&nbsp;&nbsp;

- [00:24:58](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1498) need? The recovery table names the prerequisite:&nbsp; rolling back needs v1 to read the new records,&nbsp;&nbsp;

- [00:25:07](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1507) and here that is not met. In 1 sentence: recovery&nbsp; must account for state, compatibility and external&nbsp;&nbsp;

- [00:25:16](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1516) effects, not only the application version. Data&nbsp; and sent messages stay behind. The same release,&nbsp;&nbsp;

- [00:25:25](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1525) prepared differently: v2 also writes the&nbsp; duration_minutes field that v1 reads. Can v1 take&nbsp;&nbsp;

- [00:25:34](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1534) over safely? Option A, records yes, sent emails&nbsp; no. Option B, completely, rollback restores all.&nbsp;&nbsp;

- [00:25:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1543) Option C, no, rollback is never safe. Pause the&nbsp; video, and choose before the reveal. Here is why.&nbsp;&nbsp;

- [00:25:51](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1551) v1 reads start and duration_minutes, and simply&nbsp; ignores end. It can serve all 300 records, so&nbsp;&nbsp;

- [00:26:00](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1560) the prerequisite now holds. With that, rollback is&nbsp; now feasible for the code and the records. The 40&nbsp;&nbsp;

- [00:26:10](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1570) sent emails still need correction notices, which&nbsp; makes A the right answer. Third condition. Now&nbsp;&nbsp;

- [00:26:19](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1579) no transition was prepared, so v1 cannot read the&nbsp; 300 new records. Rollback is unsafe. What restores&nbsp;&nbsp;

- [00:26:29](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1589) correct behavior? Option A, delete the 300 new&nbsp; records. Option B, roll back anyway and repair&nbsp;&nbsp;

- [00:26:37](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1597) later. Option C, a checked fix, plus corrections.&nbsp; Pause the video and choose. Forward correction:&nbsp;&nbsp;

- [00:26:46](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1606) v2.1 takes the email time from start, and it is&nbsp; checked on its recorded artifact before release.&nbsp;&nbsp;

- [00:26:54](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1614) The 300 records stay as written. Reconciliation:&nbsp; send 40 correction notices with the right time,&nbsp;&nbsp;

- [00:27:03](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1623) and mark each one sent. Recovery covered the&nbsp; version, the records and the whole inbox,&nbsp;&nbsp;

- [00:27:09](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1629) and that is why the answer is C. No magic rewind,&nbsp; just a checked fix and explicit corrections. Next,&nbsp;&nbsp;

- [00:27:18](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1638) how you count deployments without letting 1 number&nbsp; become the goal. Scene 6: do more deployments mean&nbsp;&nbsp;

- [00:27:28](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1648) better delivery? You will compute 5 measures from&nbsp; 10 deployment records, with the window and every&nbsp;&nbsp;

- [00:27:35](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1655) denominator in view. The window is 7 days, 1&nbsp; service and 10 deployments. The 5 measures,&nbsp;&nbsp;

- [00:27:44](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1664) and their meanings, come from DORA: deployment&nbsp; frequency, change lead time, the change fail rate,&nbsp;&nbsp;

- [00:27:52](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1672) the deployment rework rate and failed deployment&nbsp; recovery time. Another team reports twice as many&nbsp;&nbsp;

- [00:27:59](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1679) deployments. Is its delivery better? Option A,&nbsp; yes, more deployments mean faster delivery. Option&nbsp;&nbsp;

- [00:28:06](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1686) B, compare all 5, with definitions. Option C, yes,&nbsp; if its fail rate is lower too. Pause the video,&nbsp;&nbsp;

- [00:28:13](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1693) take a moment and choose. Each row is 1&nbsp; deployment record: its lead time in hours,&nbsp;&nbsp;

- [00:28:22](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1702) whether it failed and needed intervention,&nbsp; whether it was unplanned rework, and its&nbsp;&nbsp;

- [00:28:28](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1708) recovery time in minutes. Deployment frequency&nbsp; is 10 per 7 days, about 1.43 a day. Change lead&nbsp;&nbsp;

- [00:28:38](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1718) time is the median of the 10 lead times: 3 and 4&nbsp; sit in the middle, so 3.5 hours. Now the 2 rates,&nbsp;&nbsp;

- [00:28:47](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1727) with different numerators. D03 and D08 failed and&nbsp; needed intervention: change fail rate, 2 of 10,&nbsp;&nbsp;

- [00:28:56](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1736) so 20% of deployments. D04 and D09 were unplanned&nbsp; deployments that repaired an incident: deployment&nbsp;&nbsp;

- [00:29:06](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1746) rework rate, also 20%. Same value, but different&nbsp; records and a different meaning. Failed deployment&nbsp;&nbsp;

- [00:29:14](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1754) recovery time uses only the 2 failed deployments,&nbsp; 15 and 25 minutes, so the median is 20. It says&nbsp;&nbsp;

- [00:29:23](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1763) nothing about the recovery time of other kinds&nbsp; of incidents. 5 results, side by side, with no&nbsp;&nbsp;

- [00:29:33](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1773) combined score and no target. They describe the&nbsp; service and its delivery system, never 1 person.&nbsp;&nbsp;

- [00:29:40](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1780) So the answer is B. These are simulated teaching&nbsp; values, not a real benchmark. What carries over&nbsp;&nbsp;

- [00:29:49](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1789) is this one idea: measures support improvement&nbsp; when their definitions and consequences remain&nbsp;&nbsp;

- [00:29:56](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1796) visible. A labeled variant: D07 is recorded as 3&nbsp; bookkeeping deployments of the same change, D07a,&nbsp;&nbsp;

- [00:30:05](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1805) D07b and D07c. What improves, really? Option A,&nbsp; only the numbers, users get the same. Option B,&nbsp;&nbsp;

- [00:30:14](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1814) delivery, more often with fewer failures.&nbsp; Option C, nothing in the numbers changes. Pause,&nbsp;&nbsp;

- [00:30:21](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1821) and commit to one. The same change reaches users&nbsp; once, but the records count it 3 times. The&nbsp;&nbsp;

- [00:30:29](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1829) window now holds 12 deployments, and user value is&nbsp; unchanged. Frequency rises to 12, and both rates&nbsp;&nbsp;

- [00:30:39](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1839) fall to 16.7%. Median lead time moves from 3.5&nbsp; to 4 hours. Yet users received exactly the same&nbsp;&nbsp;

- [00:30:47](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1847) change. Option A it is. An honest reading needs&nbsp; stable definitions, context and several measures&nbsp;&nbsp;

- [00:30:56](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1856) together, so never chase 1 number alone. Next,&nbsp; what happens after every gate has passed. Scene 7:&nbsp;&nbsp;

- [00:31:06](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1866) what happens when real traffic differs from the&nbsp; test workload? A-101 passed its checks, but real&nbsp;&nbsp;

- [00:31:14](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1874) traffic includes week-view searches: requests the&nbsp; checks never ran. The chain runs left to right:&nbsp;&nbsp;

- [00:31:20](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1880) requirements and capacity assumptions, checks on&nbsp; the test workload, release A-101, and production&nbsp;&nbsp;

- [00:31:28](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1888) observations. Below that sits the request mix&nbsp; the tests used. A search the tests never ran&nbsp;&nbsp;

- [00:31:36](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1896) turns out slow. What now? Option A, drop the&nbsp; earlier checks, they missed it. Option B, treat&nbsp;&nbsp;

- [00:31:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1903) the pipeline as broken. Option C, a new check&nbsp; and a revised assumption. Pause the video here&nbsp;&nbsp;

- [00:31:49](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1909) and choose. The test workload was 100% single-day&nbsp; searches. Production sends 70% single-day and 30%&nbsp;&nbsp;

- [00:31:59](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1919) week-view searches, and the test workload sent&nbsp; none of those. 1 step on: here is the slow path.&nbsp;&nbsp;

- [00:32:07](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1927) A week view reads 7 days for every room. Week-view&nbsp; responses take about 1.4 seconds, single days 0.2,&nbsp;&nbsp;

- [00:32:16](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1936) in this simulation. The observation flows back. A&nbsp; new load check includes week-view searches at 30%,&nbsp;&nbsp;

- [00:32:25](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1945) and the assumption that every search covers 1&nbsp; day changes: about a third of searches cover a&nbsp;&nbsp;

- [00:32:32](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1952) whole week. So the answer is C. The earlier&nbsp; checks still hold for what they examined:&nbsp;&nbsp;

- [00:32:39](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1959) correct results for single-day searches. And the&nbsp; pipeline was never meant to predict everything. So&nbsp;&nbsp;

- [00:32:47](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1967) production feedback can refine the evidence model&nbsp; without making earlier checks pointless. Real&nbsp;&nbsp;

- [00:32:55](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1975) use teaches new checks; old ones still count. Now&nbsp; change only the mix. Same artifact, same settings,&nbsp;&nbsp;

- [00:33:05](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1985) just other requests. Which evidence separates&nbsp; code, configuration and demand? Option A,&nbsp;&nbsp;

- [00:33:11](https://www.youtube.com/watch?v=JY5ktB31Evo&t=1991) the artifact digest alone. Option B, runs that&nbsp; change 1 factor. Option C, the same tests,&nbsp;&nbsp;

- [00:33:20](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2000) run again. Now pause and choose. Vary the&nbsp; workload only, and keep A-101 and the settings.&nbsp;&nbsp;

- [00:33:30](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2010) The slowdown follows the week-view share, so this&nbsp; is a demand effect. Then vary only the settings,&nbsp;&nbsp;

- [00:33:39](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2019) and then only the artifact. 3 runs, 1 changed&nbsp; factor each, tell code, configuration and demand&nbsp;&nbsp;

- [00:33:46](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2026) effects apart. That was option B, runs that change&nbsp; 1 factor. So 1 artifact can behave differently&nbsp;&nbsp;

- [00:33:54](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2034) under another load. Last scene: what a release&nbsp; decision still needs beyond green checks. Scene 8:&nbsp;&nbsp;

- [00:34:04](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2044) what does a release decision need beyond&nbsp; green checks? 1 short record for A-101,&nbsp;&nbsp;

- [00:34:11](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2051) built step by step: what it changes, what was&nbsp; checked, who is affected and how to recover.&nbsp;&nbsp;

- [00:34:18](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2058) Every check on A-101 passed. What else does the&nbsp; release decision need? Option A, users affected,&nbsp;&nbsp;

- [00:34:26](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2066) risks, how to recover. Option B, nothing,&nbsp; green means ready. Option C, the same checks,&nbsp;&nbsp;

- [00:34:33](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2073) run once more. Pause the video and choose. So, 1&nbsp; step on, the record starts with what changes and&nbsp;&nbsp;

- [00:34:40](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2080) what was checked. A booking of exactly 120 minutes&nbsp; is accepted, and A-101 comes from r7 and lock L1,&nbsp;&nbsp;

- [00:34:50](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2090) with the focused and broader checks passed. 1&nbsp; step on: who is affected? Everyone who books&nbsp;&nbsp;

- [00:34:57](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2097) a 120-minute slot. No stored format change, so&nbsp; the previous artifact reads every record. Known&nbsp;&nbsp;

- [00:35:04](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2104) limitation: week-view search load is not yet in&nbsp; the representative checks. And the last step:&nbsp;&nbsp;

- [00:35:11](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2111) how to watch and how to recover. All users at&nbsp; once, with quick_rebook still switched off. The&nbsp;&nbsp;

- [00:35:20](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2120) monitoring question here: are 120-minute requests&nbsp; confirmed, and 121-minute requests still rejected?&nbsp;&nbsp;

- [00:35:29](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2129) Recovery means redeploying the previous artifact,&nbsp; with nothing to migrate back. The decision:&nbsp;&nbsp;

- [00:35:36](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2136) ready for all users, because the risks and the&nbsp; way back are written down. The answer is A. Here&nbsp;&nbsp;

- [00:35:44](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2144) is the principle of this scene: release readiness&nbsp; is an evidence-based decision under stated risk,&nbsp;&nbsp;

- [00:35:52](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2152) not a decorative status badge. In short, ready&nbsp; means you know the risks and how to recover. Now&nbsp;&nbsp;

- [00:36:00](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2160) take away the safe recovery path. Same artifact,&nbsp; same checks, but the release also changes the&nbsp;&nbsp;

- [00:36:08](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2168) stored booking format, so rollback is no longer&nbsp; safe. What changes in the decision? Option A,&nbsp;&nbsp;

- [00:36:15](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2175) nothing, the tests are unchanged. Option B, more&nbsp; evidence, and a smaller first cohort. Option C,&nbsp;&nbsp;

- [00:36:23](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2183) release to all, and fix forward if needed. Pause&nbsp; and choose. 3 rows change: compatibility, the&nbsp;&nbsp;

- [00:36:33](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2193) exposure plan and the recovery plan. The checked&nbsp; artifact and its tests stay exactly as they were.&nbsp;&nbsp;

- [00:36:41](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2201) More evidence comes before exposure: a forward&nbsp; correction, checked and ready before release,&nbsp;&nbsp;

- [00:36:48](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2208) a compatibility check, and a stop condition for&nbsp; the first cohort. Decision: ready for a 5% cohort,&nbsp;&nbsp;

- [00:36:55](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2215) not yet for everyone. The answer is B. An&nbsp; approval never stands in for verification here;&nbsp;&nbsp;

- [00:37:02](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2222) the record adds evidence and narrows exposure.&nbsp; That completes the 8 scenes. The next page gathers&nbsp;&nbsp;

- [00:37:10](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2230) their principles and 6 checks. 8 principles, one&nbsp; per scene. Keep each result tied to its check&nbsp;&nbsp;

- [00:37:20](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2240) and the released change. Say which decision runs&nbsp; automatically. Ship what you checked, then check&nbsp;&nbsp;

- [00:37:26](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2246) its settings too. Installing and showing are 2&nbsp; separate steps. Going back to old code leaves&nbsp;&nbsp;

- [00:37:33](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2253) stored data and sent messages behind. Count with&nbsp; clear definitions, real use teaches new checks,&nbsp;&nbsp;

- [00:37:40](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2260) and ready means you know the risks and exactly&nbsp; how to recover. Settle each answer first. Question&nbsp;&nbsp;

- [00:37:47](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2267) one: what separates continuous delivery from&nbsp; continuous deployment here? Have your answer&nbsp;&nbsp;

- [00:37:52](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2272) ready? Then let's open it. A releasable state with&nbsp; an explicit production decision, against automatic&nbsp;&nbsp;

- [00:37:59](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2279) production deployment of changes that pass the&nbsp; declared gates. Question 2: why keep configuration&nbsp;&nbsp;

- [00:38:06](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2286) visible when promoting 1 artifact? Decide first,&nbsp; then open it. Configuration can change behavior&nbsp;&nbsp;

- [00:38:13](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2293) independently of artifact identity, just as&nbsp; the log-only setting did earlier. Question 3:&nbsp;&nbsp;

- [00:38:21](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2301) what is the change fail rate in the ten-deployment&nbsp; fixture? Work it out, then open it. 2 of 10&nbsp;&nbsp;

- [00:38:29](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2309) deployments required immediate intervention, so&nbsp; the rate is 20%. Question 4: does a notification&nbsp;&nbsp;

- [00:38:36](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2316) already delivered disappear after code rollback?&nbsp; Yes or no? Let's see. No. External effects need&nbsp;&nbsp;

- [00:38:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2323) their own reconciliation or compensating behavior.&nbsp; Question 5: why can the same artifact require new&nbsp;&nbsp;

- [00:38:51](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2331) release evidence under different settings?&nbsp; Think about it, then open. Configuration,&nbsp;&nbsp;

- [00:38:57](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2337) identity, permissions and dependencies can change&nbsp; behavior, even when the artifact digest stays&nbsp;&nbsp;

- [00:39:03](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2343) fixed. The last check leaves room booking behind.&nbsp; A command-line release was tested from source,&nbsp;&nbsp;

- [00:39:11](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2351) but users download a separately rebuilt package.&nbsp; What connects their result to those checks? Pause&nbsp;&nbsp;

- [00:39:18](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2358) the video and decide. Identify the distributed&nbsp; artifact and its resolved build inputs. Promote&nbsp;&nbsp;

- [00:39:27](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2367) the verified package where possible, or verify&nbsp; the rebuilt artifact and the relevant environment.&nbsp;&nbsp;

- [00:39:33](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2373) Matching source alone leaves other inputs&nbsp; unsettled. Recognize this one? It is the trap of&nbsp;&nbsp;

- [00:39:41](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2381) scene 3, where r7 was rebuilt with a new lock, now&nbsp; in a different setting. The last page holds next&nbsp;&nbsp;

- [00:39:49](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2389) week's question, the terms and the sources. Week&nbsp; 11 starts from this question: which observation,&nbsp;&nbsp;

- [00:39:58](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2398) exactly, would help you distinguish the possible&nbsp; causes of a failure? Now, the service is in use,&nbsp;&nbsp;

- [00:40:05](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2405) and a symptom users see is separate from the&nbsp; evidence that explains it. 3 things carry forward:&nbsp;&nbsp;

- [00:40:12](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2412) A-101 in production, with its release record, then&nbsp; the quick_rebook flag and its user-outcome limit,&nbsp;&nbsp;

- [00:40:22](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2422) and the week-view searches with their new&nbsp; representative check. In practice, some examples&nbsp;&nbsp;

- [00:40:28](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2428) from 2026. GitHub Actions and GitLab CI run the&nbsp; gates. Container images built with Docker are&nbsp;&nbsp;

- [00:40:35](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2435) common release artifacts. Terraform or OpenTofu&nbsp; describe environments as code. And feature flags?&nbsp;&nbsp;

- [00:40:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2443) OpenFeature or Unleash control them. Each one is a&nbsp; dated example, and every decision in this lecture&nbsp;&nbsp;

- [00:40:51](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2451) stays the same, whichever of them you use. In&nbsp; the middle you find the terms of this week,&nbsp;&nbsp;

- [00:40:59](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2459) from continuous integration and gate to artifact,&nbsp; digest and lock, then exposure, rollback,&nbsp;&nbsp;

- [00:41:06](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2466) reconciliation and the 2 rates you computed.&nbsp; On the right are the 4 sources of this lecture:&nbsp;&nbsp;

- [00:41:15](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2475) the software engineering body of knowledge and&nbsp; the computing curricula final report. Then,&nbsp;&nbsp;

- [00:41:21](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2481) finally, the supply chain levels specification,&nbsp; and the current guide to delivery metrics from&nbsp;&nbsp;

- [00:41:28](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2488) DORA. So today you followed 1 change through its&nbsp; scoped gates, separated 3 continuous practices,&nbsp;&nbsp;

- [00:41:37](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2497) promoted the artifact you checked and checked&nbsp; its settings, and kept deployment apart from&nbsp;&nbsp;

- [00:41:43](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2503) user exposure. You recovered with stored state&nbsp; and sent emails in view, counted 5 measures with&nbsp;&nbsp;

- [00:41:50](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2510) their denominators, turned the week-view searches&nbsp; into a new check, and wrote a release record that&nbsp;&nbsp;

- [00:41:58](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2518) states its risks. Thank you for watching, and&nbsp; I will see you in the next lecture, week 11,&nbsp;&nbsp;

- [00:42:06](https://www.youtube.com/watch?v=JY5ktB31Evo&t=2526) on reliability and observability, where&nbsp; a symptom finally meets its explanation.
