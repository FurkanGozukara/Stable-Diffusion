# Bottlenecks Explained: Why Faster Coding Is Not Enough | Software Engineering Full Course, Lecture 4

## Full tutorial link > https://www.youtube.com/watch?v=SQ6TDGisaC0
## Written guide, chapter notes and full transcript > https://furkangozukara.com/videos/bottlenecks-explained-why-faster-coding-is-not-enough-software/

[![Bottlenecks Explained: Why Faster Coding Is Not Enough | Software Engineering Full Course, Lecture 4](https://i.ytimg.com/vi/SQ6TDGisaC0/maxresdefault.jpg)](https://www.youtube.com/watch?v=SQ6TDGisaC0 "Bottlenecks Explained: Why Faster Coding Is Not Enough | Software Engineering Full Course, Lecture 4")

<table><tr><td><b>🌐&nbsp;Website</b></td><td><a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/furkangozukara.com-Apps%2C%20Tutorials%20%26%20Courses-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="furkangozukara.com"></a></td></tr><tr><td><b>📺&nbsp;Watch&nbsp;&amp;&nbsp;join</b></td><td><a href="https://www.youtube.com/@SECourses"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&logo=youtube&logoColor=white" alt="SECourses on YouTube"></a> <a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-SECourses-F96854?style=for-the-badge&logo=patreon&logoColor=white" alt="SECourses on Patreon"></a> <a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/discord/772774097734074388?style=for-the-badge&label=Discord&logo=discord&logoColor=white&color=5865F2" alt="SECourses Discord"></a></td></tr><tr><td><b>🎓&nbsp;Udemy&nbsp;courses</b></td><td><a href="https://www.udemy.com/course/comfyui-complete-course-ai-image-generation-editing/?referralCode=A5E3ABF2CE7B485DA84E"><img src="https://img.shields.io/badge/Udemy-ComfyUI%20%26%20FLUX-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: ComfyUI & FLUX"></a> <a href="https://www.udemy.com/course/generative-ai-image-video-audio-swarmui/?referralCode=5CD89FCFD44030920A8F"><img src="https://img.shields.io/badge/Udemy-AI%20Video%20%26%20Image-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: AI Video & Image"></a> <a href="https://www.udemy.com/course/ai-video-upscaling-upscale-videos-photos-4k/?referralCode=E3A1D9E8D599D577605F"><img src="https://img.shields.io/badge/Udemy-AI%20Upscaling-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: AI Upscaling"></a> <a href="https://www.udemy.com/course/lora-training-ai-model-fine-tuning-train-your-own-ai/?referralCode=9147E67185C11E16ABE4"><img src="https://img.shields.io/badge/Udemy-LoRA%20Training-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: LoRA Training"></a></td></tr><tr><td><b>🔗&nbsp;Follow</b></td><td><a href="https://www.linkedin.com/in/furkangozukara/"><img src="https://img.shields.io/badge/LinkedIn-Furkan%20G%C3%B6z%C3%BCkara-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Furkan Gözükara on LinkedIn"></a> <a href="https://x.com/FurkanGozukara"><img src="https://img.shields.io/badge/X-@FurkanGozukara-000000?style=for-the-badge&logo=x&logoColor=white" alt="Furkan Gözükara on X"></a> <a href="https://medium.com/@furkangozukara"><img src="https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white" alt="Furkan Gözükara on Medium"></a> <a href="https://civitai.com/user/SECourses/articles"><img src="https://img.shields.io/badge/CivitAI-Articles-1971C2?style=for-the-badge&logo=civitai&logoColor=white" alt="SECourses on CivitAI"></a> <a href="https://www.deviantart.com/monstermmorpg"><img src="https://img.shields.io/badge/DeviantArt-Gallery-05CC47?style=for-the-badge&logo=deviantart&logoColor=white" alt="DeviantArt gallery"></a></td></tr><tr><td><b>☕&nbsp;Support</b></td><td><a href="https://www.buymeacoffee.com/DrFurkan"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-DrFurkan-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee"></a> <a href="https://hits.sh/github.com/FurkanGozukara/Stable-Diffusion/blob/main/Tutorials/Bottlenecks-Explained-Why-Faster-Coding-Is-Not-Enough-Software-Engineering-Full-Course-Lecture-4.md"><img src="https://hits.sh/github.com/FurkanGozukara/Stable-Diffusion/blob/main/Tutorials/Bottlenecks-Explained-Why-Faster-Coding-Is-Not-Enough-Software-Engineering-Full-Course-Lecture-4.md.svg?style=for-the-badge&label=Views&color=0EA5E9&labelColor=1F2937" alt="Page views"></a></td></tr></table>


This is the fourth lecture of the Software Engineering course. A small team builds Campus Rooms, a fictional room-booking service, with eight work cards on one board: after four rounds every station has been busy, yet only three cards are done and five wait for review. Eight interactive scenes answer one question: where is work waiting, and what would actually improve the flow?

Links:

SECourses Patreon: [ [https://www.patreon.com/SECourses](https://www.patreon.com/SECourses) ]

SECourses Discord: [ [https://discord.com/servers/software-engineering-courses-secourses-772774097734074388](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) ]

You will learn why finished parts can still be one late discovery, how to find a bottleneck from queues instead of from how busy people look, why a work-in-progress limit shortens cycle time while lead time stays the same, why a range with its assumptions beats a single number, which next step reduces the most uncertainty, what separates coded from ready to rely on, and how to test a process change like a hypothesis.

Main topics include feedback batches and slices, increments and iterations, plan-driven work, Scrum and Kanban, bottlenecks, work in progress, throughput, work item age, cycle time and lead time, estimates and ranges, risk, reversibility, cost of delay, the Definition of Done, blameless retrospectives and sources.

Use the chapters to jump to any scene, the measures, the principles or the sources.

Chapters:

[00:00:00](https://youtu.be/SQ6TDGisaC0?t=0) Everyone is busy: why are only three cards done?

[00:00:56](https://youtu.be/SQ6TDGisaC0?t=56) Is everyone busy? Every station worked, three cards done

[00:01:14](https://youtu.be/SQ6TDGisaC0?t=74) The question of this week: where is work waiting?

[00:01:39](https://youtu.be/SQ6TDGisaC0?t=99) Five cards wait for review, and four questions follow

[00:02:44](https://youtu.be/SQ6TDGisaC0?t=164) From week 3's models to the eight work cards

[00:03:44](https://youtu.be/SQ6TDGisaC0?t=224) How the board works, and what you will learn

[00:04:42](https://youtu.be/SQ6TDGisaC0?t=282) Feedback batches: when would the team learn it was wrong?

[00:05:55](https://youtu.be/SQ6TDGisaC0?t=355) One large batch: the misunderstanding shows in round 9

[00:06:51](https://youtu.be/SQ6TDGisaC0?t=411) Small usable slices: the same misunderstanding found in round 3

[00:07:47](https://youtu.be/SQ6TDGisaC0?t=467) Increment versus iteration, and the principle of early feedback

[00:08:30](https://youtu.be/SQ6TDGisaC0?t=510) Later feedback points: more finished work to reconsider

[00:10:17](https://youtu.be/SQ6TDGisaC0?t=617) Small slices still need an agreed identity interface

[00:12:01](https://youtu.be/SQ6TDGisaC0?t=721) Plan-driven, Scrum and Kanban: what does each make visible?

[00:12:55](https://youtu.be/SQ6TDGisaC0?t=775) How each approach coordinates and what it shows

[00:14:00](https://youtu.be/SQ6TDGisaC0?t=840) When feedback arrives, and what stays open to change

[00:14:56](https://youtu.be/SQ6TDGisaC0?t=896) Where each approach is strongest, and why meetings alone fail

[00:15:50](https://youtu.be/SQ6TDGisaC0?t=950) Incidents at unknown times: every approach needs new policies

[00:17:30](https://youtu.be/SQ6TDGisaC0?t=1050) Stepping the board: where does the next card wait?

[00:18:32](https://youtu.be/SQ6TDGisaC0?t=1112) Rounds 1 to 4: the review queue grows to five

[00:19:55](https://youtu.be/SQ6TDGisaC0?t=1195) Rounds 5 to 9: review sets the board's pace

[00:20:49](https://youtu.be/SQ6TDGisaC0?t=1249) Doubling implementation: the Run button and the same finish

[00:21:48](https://youtu.be/SQ6TDGisaC0?t=1308) Why doubling implementation did not double completion

[00:22:26](https://youtu.be/SQ6TDGisaC0?t=1346) Doubling review instead: done in round 5, the limit moves

[00:24:07](https://youtu.be/SQ6TDGisaC0?t=1447) Which clock does the person who asked experience?

[00:25:06](https://youtu.be/SQ6TDGisaC0?t=1506) Asked, started, finished: lead time and cycle time

[00:26:07](https://youtu.be/SQ6TDGisaC0?t=1567) Waiting in Ready: inside lead time, outside cycle time

[00:26:27](https://youtu.be/SQ6TDGisaC0?t=1587) A work-in-progress limit of 2 with the same demand

[00:27:29](https://youtu.be/SQ6TDGisaC0?t=1649) Work item age and a shorter cycle time

[00:28:09](https://youtu.be/SQ6TDGisaC0?t=1689) Lead time unchanged: the waiting moved outside the boundary

[00:28:44](https://youtu.be/SQ6TDGisaC0?t=1724) "Three days": effort, elapsed time or a promise?

[00:29:52](https://youtu.be/SQ6TDGisaC0?t=1792) Behind the number: known work, dependencies, open questions

[00:30:26](https://youtu.be/SQ6TDGisaC0?t=1826) Five similar changes: a range instead of one number

[00:31:11](https://youtu.be/SQ6TDGisaC0?t=1871) The cost after the estimate: waiting and continuing support

[00:31:42](https://youtu.be/SQ6TDGisaC0?t=1902) Identity interface not agreed: widen or qualify the estimate

[00:33:32](https://youtu.be/SQ6TDGisaC0?t=2012) Which next step reduces uncertainty? A decision table

[00:34:26](https://youtu.be/SQ6TDGisaC0?t=2066) Judging three candidates on five criteria, row by row

[00:35:40](https://youtu.be/SQ6TDGisaC0?t=2140) Investigate, implement, reduce scope or defer, and opportunity cost

[00:36:25](https://youtu.be/SQ6TDGisaC0?t=2185) A hard-to-reverse identity choice changes the order

[00:37:49](https://youtu.be/SQ6TDGisaC0?t=2269) The smallest estimate can be the most expensive choice

[00:38:39](https://youtu.be/SQ6TDGisaC0?t=2319) The code runs: is the cancellation change done?

[00:40:00](https://youtu.be/SQ6TDGisaC0?t=2400) A completion policy with five kinds of evidence

[00:40:59](https://youtu.be/SQ6TDGisaC0?t=2459) Acceptance examples versus the Definition of Done

[00:41:19](https://youtu.be/SQ6TDGisaC0?t=2479) An internal wording fix: the same policy, relevant evidence

[00:42:55](https://youtu.be/SQ6TDGisaC0?t=2575) The review queue keeps growing: a blameless system view

[00:44:20](https://youtu.be/SQ6TDGisaC0?t=2660) A process change stated and tested like a hypothesis

[00:45:16](https://youtu.be/SQ6TDGisaC0?t=2716) Faster but shallower review: flow and quality together

[00:46:55](https://youtu.be/SQ6TDGisaC0?t=2815) Five measures of one board and their boundaries

[00:48:28](https://youtu.be/SQ6TDGisaC0?t=2908) Eight principles of development flow and decisions

[00:49:30](https://youtu.be/SQ6TDGisaC0?t=2970) Six checks with answers, including a library team

[00:51:16](https://youtu.be/SQ6TDGisaC0?t=3076) What carries forward to week 5, and the sources

This lecture is for students of the Software Engineering course and for anyone whose team is busy all day and still waits for results. Every name, number and round is a teaching example from the fictional Campus Rooms service.

Background music in the silences: Infinity, Serene View, Romantic 05, Relaxation 04, Digital Clouds, Your Breath, Stylz, Down the River, Vastness, Opalescent, Curiosity, Pilates and Yoga (Mixkit, Stock Music Free License).

For questions, updates and the rest of the course, check the links in this description, the pinned comment, Patreon, Discord and the comments below. Thank you for watching.



### Video Transcription


- [00:00:00](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=0) Greetings everyone. This is week 4 of the Software&nbsp; Engineering course, and today I am going to show&nbsp;&nbsp;

- [00:00:06](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=6) you why a busy team can still finish only 3 cards.&nbsp; Here is the situation. A small team is improving&nbsp;&nbsp;

- [00:00:13](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=13) Campus Rooms, our fictional booking service. 8&nbsp; work cards, 1 board, and 4 rounds of work so far.&nbsp;&nbsp;

- [00:00:20](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=20) The board has 5 columns. Ready holds the cards&nbsp; nobody has started, and it is empty. Implementing&nbsp;&nbsp;

- [00:00:26](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=26) takes 2 cards per round, and this round it worked&nbsp; on W07 and W08. Then comes Waiting for review,&nbsp;&nbsp;

- [00:00:35](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=35) with 5 cards. The Review step finishes 1 card per&nbsp; round, and this round it finished W03. Done holds&nbsp;&nbsp;

- [00:00:43](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=43) 3 cards. Now room staff ask a question: when&nbsp; will W05, accessible feedback, be ready? W05&nbsp;&nbsp;

- [00:00:52](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=52) is right here, in the waiting column, with a blue&nbsp; ring around it. Before answering, a very common&nbsp;&nbsp;

- [00:00:57](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=57) first question is whether everybody is working&nbsp; hard. I click Is everyone busy, and the answer&nbsp;&nbsp;

- [00:01:02](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=62) appears below the board. Implementation took 2&nbsp; cards in every round, and review took 1 card in&nbsp;&nbsp;

- [00:01:08](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=68) every round it could. So yes, everyone is busy.&nbsp; And still only 3 of 8 cards are done. That is the&nbsp;&nbsp;

- [00:01:15](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=75) question of this week, in the middle card: where&nbsp; is work waiting, and what would actually improve&nbsp;&nbsp;

- [00:01:21](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=81) the flow? The card offers 3 answers. Option A,&nbsp; speed up implementation, because it looks busiest.&nbsp;&nbsp;

- [00:01:29](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=89) Option B, find where cards wait and improve that&nbsp; step. Option C, start more cards so nobody is&nbsp;&nbsp;

- [00:01:36](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=96) idle. Pause and pick one. Keep your answer,&nbsp; because scene 3 tests it on exactly this board.&nbsp;&nbsp;

- [00:01:43](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=103) Now I click Where is the work waiting, and the&nbsp; review column lights up. 5 cards wait for review,&nbsp;&nbsp;

- [00:01:50](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=110) and W05 is one of them. Its developer finished&nbsp; it, and nobody can use it yet. The waiting, not&nbsp;&nbsp;

- [00:01:56](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=116) the working, decides when people get it. On the&nbsp; right are 4 questions this lecture answers. First,&nbsp;&nbsp;

- [00:02:02](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=122) when does the team learn it built the wrong thing?&nbsp; Scenes 1 and 2 answer that one, about feedback.&nbsp;&nbsp;

- [00:02:09](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=129) Second, where is the work waiting, and for how&nbsp; long? That is scenes 3 and 4, about flow. Third,&nbsp;&nbsp;

- [00:02:16](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=136) what does three days promise, and what should&nbsp; come first? Scenes 5 and 6. And fourth, when is&nbsp;&nbsp;

- [00:02:22](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=142) a change done, and did a change to the process&nbsp; itself help? Scenes 7 and 8. So this lecture&nbsp;&nbsp;

- [00:02:28](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=148) builds 1 board, and the decisions around it. Check&nbsp; out the tutorial description to see the chapters,&nbsp;&nbsp;

- [00:02:34](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=154) so you can jump to any scene. To move between&nbsp; pages I use the arrow buttons at the top right,&nbsp;&nbsp;

- [00:02:40](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=160) and I click the next page button now. Before the&nbsp; first scene, let me connect this to week 3. Week&nbsp;&nbsp;

- [00:02:47](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=167) 3 drew 5 models of 1 booking, B-001: a journey, 2&nbsp; state models, a data model, a decision table and&nbsp;&nbsp;

- [00:02:54](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=174) sequence diagrams. And week 3 ended on a question:&nbsp; who turns these models into working behavior,&nbsp;&nbsp;

- [00:03:01](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=181) in what order, and where does that work wait? This&nbsp; lecture starts with the last part. The example&nbsp;&nbsp;

- [00:03:08](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=188) this week is 8 work cards. W01, the conflict rule.&nbsp; W02, the duration boundary. W03, cancellation&nbsp;&nbsp;

- [00:03:17](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=197) ownership. And W04, room closure. W05, accessible&nbsp; feedback. W06, notification recovery. W07,&nbsp;&nbsp;

- [00:03:26](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=206) search response time. And W08, support diagnosis.&nbsp; Each card is 1 piece of work on Campus Rooms.&nbsp;&nbsp;

- [00:03:33](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=213) Room closure is still an open need, as in weeks&nbsp; 1 and 2, and it gets its answer only in week 14.&nbsp;&nbsp;

- [00:03:40](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=220) Here it is simply 1 card among 8. How the board&nbsp; works: time moves in rounds. Implementation takes&nbsp;&nbsp;

- [00:03:47](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=227) 2 cards per round, and review takes 1. A card&nbsp; implemented in a round joins the review queue&nbsp;&nbsp;

- [00:03:54](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=234) for the following round. Every card is the&nbsp; same size, and all 8 are requested at round 0.&nbsp;&nbsp;

- [00:04:00](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=240) Rounds are teaching units, not measured developer&nbsp; performance, so the board is a model you can&nbsp;&nbsp;

- [00:04:05](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=245) reason about. On the right, what you will be able&nbsp; to do by the end. First, distinguish iteration,&nbsp;&nbsp;

- [00:04:11](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=251) increments, and a single large batch of delivery.&nbsp; Second, locate a bottleneck using queues and&nbsp;&nbsp;

- [00:04:17](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=257) completion evidence. Third, distinguish work&nbsp; in progress, throughput, cycle time and lead&nbsp;&nbsp;

- [00:04:23](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=263) time. Fourth, explain an estimate as conditional&nbsp; information rather than a guarantee. And fifth,&nbsp;&nbsp;

- [00:04:30](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=270) choose a next action using risk, dependency,&nbsp; feedback value and capacity. That is the whole&nbsp;&nbsp;

- [00:04:36](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=276) route, so let's open the first scene with the next&nbsp; page button. This is the first scene, an anchor&nbsp;&nbsp;

- [00:04:43](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=283) scene, so we take our time. Its title asks: when&nbsp; would the team learn it built the wrong thing? The&nbsp;&nbsp;

- [00:04:49](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=289) red banner at the top holds the one thing that&nbsp; goes wrong. The team has misunderstood 1 need:&nbsp;&nbsp;

- [00:04:54](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=294) students need clear cancellation feedback. The&nbsp; same misunderstanding sits in both plans, and the&nbsp;&nbsp;

- [00:05:00](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=300) rounds here are teaching units, not real days.&nbsp; 2 lanes, 2 plans for the same 8 cards. Plan 1,&nbsp;&nbsp;

- [00:05:08](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=308) at the top, builds everything and integrates&nbsp; at the end. Plan 2, below, uses small slices&nbsp;&nbsp;

- [00:05:14](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=314) early. Before any step, decide. When would the&nbsp; team learn that its cancellation messages miss&nbsp;&nbsp;

- [00:05:22](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=322) what people need? Option A, when the last card&nbsp; is finished. Option B, when people use a small&nbsp;&nbsp;

- [00:05:29](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=329) working part. Option C, only after the release.&nbsp; Pause here and choose. A finished card only tells&nbsp;&nbsp;

- [00:05:37](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=337) you that the code exists. The need shows up when&nbsp; a person actually uses the result, so keep that&nbsp;&nbsp;

- [00:05:44](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=344) in mind as we step. To move through a scene I use&nbsp; the Step button at the top right, and the dots in&nbsp;&nbsp;

- [00:05:50](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=350) What is happening count the states. I click Step&nbsp; to follow plan 1. Plan 1 builds 1 card per round:&nbsp;&nbsp;

- [00:05:58](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=358) W01, the conflict rule, in round 1, then the&nbsp; duration boundary, then cancellation ownership,&nbsp;&nbsp;

- [00:06:04](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=364) and so on, up to support diagnosis in round 8. In&nbsp; round 9, the team integrates all 8. Until then,&nbsp;&nbsp;

- [00:06:11](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=371) nothing can be used, so nobody outside the&nbsp; team can tell whether the cards are right.&nbsp;&nbsp;

- [00:06:16](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=376) I click Step. People first use the result in&nbsp; round 9, and now the misunderstanding shows:&nbsp;&nbsp;

- [00:06:23](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=383) the cancellation messages do not tell people&nbsp; clearly what happened. Look at the rework: every&nbsp;&nbsp;

- [00:06:30](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=390) card's messages are re-examined after integration.&nbsp; All 8 cards are outlined in red, because in one&nbsp;&nbsp;

- [00:06:36](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=396) integrated whole, nobody knows yet which card is&nbsp; wrong. That is a late discovery: 8 finished cards,&nbsp;&nbsp;

- [00:06:43](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=403) and 1 misunderstanding found at the very end. Now&nbsp; let's follow plan 2. I click Step. Plan 2 builds&nbsp;&nbsp;

- [00:06:51](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=411) a small usable slice first: book a room and cancel&nbsp; it, with the messages people see. Slice 1 holds 3&nbsp;&nbsp;

- [00:06:58](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=418) cards: the conflict rule, cancellation ownership&nbsp; and accessible feedback. Slice 2 adds booking&nbsp;&nbsp;

- [00:07:04](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=424) limits and the notices people receive, and slice&nbsp; 3 adds faster search and support answers. After&nbsp;&nbsp;

- [00:07:11](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=431) each slice, people use it: the blue circles&nbsp; mark those moments. Same cards, same team,&nbsp;&nbsp;

- [00:07:17](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=437) same misunderstanding. The only difference is&nbsp; when a real person touches the work. I click&nbsp;&nbsp;

- [00:07:22](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=442) Step. People try slice 1 in round 3, and the&nbsp; unclear cancellation message shows at once,&nbsp;&nbsp;

- [00:07:30](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=450) because this slice is exactly where people&nbsp; cancel a booking. And look at what changes:&nbsp;&nbsp;

- [00:07:36](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=456) only accessible feedback, 1 card. Nothing else&nbsp; was built yet on the wrong message, so the fix&nbsp;&nbsp;

- [00:07:42](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=462) is small and early. I click Step. 2 words come&nbsp; out of this. Each slice adds usable capability:&nbsp;&nbsp;

- [00:07:50](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=470) that is an increment. Changing the message after&nbsp; feedback revises the team's understanding: that&nbsp;&nbsp;

- [00:07:56](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=476) is an iteration. So an increment adds something&nbsp; people can use, and an iteration goes back over&nbsp;&nbsp;

- [00:08:03](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=483) what you believed. Small slices give you both,&nbsp; early. I click Step. Learned in round 3 instead of&nbsp;&nbsp;

- [00:08:10](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=490) round 9, with 1 card to revise instead of 8. The&nbsp; principle: shorter feedback loops can expose wrong&nbsp;&nbsp;

- [00:08:18](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=498) assumptions earlier; useful increments must still&nbsp; make sense as a system. In short: show slices&nbsp;&nbsp;

- [00:08:24](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=504) early, and make them fit. That last part matters,&nbsp; and the next 2 conditions test it. Now let's&nbsp;&nbsp;

- [00:08:30](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=510) change 1 condition. The presets sit at the top of&nbsp; the rail. I click Later feedback, and the scene&nbsp;&nbsp;

- [00:08:36](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=516) starts again at its first state under the new&nbsp; condition. Same slices, same misunderstanding.&nbsp;&nbsp;

- [00:08:43](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=523) Only the moment people first use the work&nbsp; moves. The question: keep the misunderstanding,&nbsp;&nbsp;

- [00:08:47](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=527) but let people see the work later. What changes?&nbsp; Option A, nothing, the fix is the same. Option B,&nbsp;&nbsp;

- [00:08:56](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=536) more finished work must be reconsidered. Option C,&nbsp; the misunderstanding goes away. Pause and decide.&nbsp;&nbsp;

- [00:09:04](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=544) Think about what sits on top of a wrong message.&nbsp; Every card built after it may copy it or depend on&nbsp;&nbsp;

- [00:09:10](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=550) it. Let's move the feedback point. I click Step.&nbsp; Feedback in round 3, as before: the first slice is&nbsp;&nbsp;

- [00:09:17](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=557) in use, and only its cancellation message changes.&nbsp; 1 card to reconsider, accessible feedback. I click&nbsp;&nbsp;

- [00:09:25](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=565) Step. Now feedback arrives only in round 6.&nbsp; By then, the second slice reused the unclear&nbsp;&nbsp;

- [00:09:32](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=572) cancellation message in its notices. 2 cards to&nbsp; reconsider: accessible feedback and notification&nbsp;&nbsp;

- [00:09:38](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=578) recovery. Same misunderstanding, 3 rounds later,&nbsp; and the work to redo has doubled. I click Step to&nbsp;&nbsp;

- [00:09:45](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=585) push the feedback point to the very end. Feedback&nbsp; only in round 9, as in the batch. Now every card's&nbsp;&nbsp;

- [00:09:52](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=592) messages are re-examined after integration: all 8&nbsp; cards, in the lane at the top. 1 misunderstanding,&nbsp;&nbsp;

- [00:09:59](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=599) and the later you learn it, the more finished work&nbsp; stands on it. I click Step for the summary. 1,&nbsp;&nbsp;

- [00:10:06](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=606) then 2, then 8 cards to redo. The feedback&nbsp; point decides how much work stands on a&nbsp;&nbsp;

- [00:10:13](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=613) wrong assumption. That is the first half of the&nbsp; principle. Now the second half: useful increments&nbsp;&nbsp;

- [00:10:20](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=620) must still make sense as a system. I click&nbsp; Interface, the third preset. The constraint:&nbsp;&nbsp;

- [00:10:27](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=627) the identity interface must be agreed before&nbsp; slices 2 and 3. Both need to know who a member is.&nbsp;&nbsp;

- [00:10:34](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=634) Can each slice decide that on its own? Option A,&nbsp; yes, slices are independent. Option B, agree the&nbsp;&nbsp;

- [00:10:41](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=641) interface first. Option C, decide it at the end.&nbsp; Pause and choose before I step. Small slices sound&nbsp;&nbsp;

- [00:10:49](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=649) independent, but they share parts of the system&nbsp; underneath. Let me show that dependency. I click&nbsp;&nbsp;

- [00:10:54](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=654) Step. Here it is: slices 2 and 3 both depend&nbsp; on 1 decision, agree the identity interface,&nbsp;&nbsp;

- [00:11:02](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=662) and that decision has to come before either&nbsp; slice is built. What happens if the team skips&nbsp;&nbsp;

- [00:11:08](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=668) that decision and lets each slice move fast on&nbsp; its own? I click Step. Without the agreement,&nbsp;&nbsp;

- [00:11:15](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=675) slices 2 and 3 each assume their own way of naming&nbsp; a member, and joining them later reopens both. 2&nbsp;&nbsp;

- [00:11:23](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=683) fast slices, 1 slow repair. Small does not mean&nbsp; independent. Slices still need an agreed interface&nbsp;&nbsp;

- [00:11:30](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=690) and a sensible order. I click Step to see the&nbsp; fix. Agree the identity interface by round 3,&nbsp;&nbsp;

- [00:11:37](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=697) then build both slices on it. Now both carry the&nbsp; green agreed interface tag, and they fit together&nbsp;&nbsp;

- [00:11:44](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=704) as one system. So the full principle: shorter&nbsp; feedback loops expose wrong assumptions earlier,&nbsp;&nbsp;

- [00:11:51](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=711) and useful increments must still make sense as a&nbsp; system. Next, how teams organize this feedback. I&nbsp;&nbsp;

- [00:11:58](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=718) click the next page button. The second scene is a&nbsp; bridge scene, and its title asks: does a meeting&nbsp;&nbsp;

- [00:12:05](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=725) create a feedback loop by itself? 3 columns, 3&nbsp; ways to coordinate the same team. Plan-driven work&nbsp;&nbsp;

- [00:12:13](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=733) agrees a plan up front. Iterative timeboxes,&nbsp; as in Scrum, set a goal for each Sprint. And&nbsp;&nbsp;

- [00:12:19](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=739) flow policies, as in Kanban, keep a visible&nbsp; workflow with explicit policies. Decide first:&nbsp;&nbsp;

- [00:12:26](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=746) 3 teams build the same capability. Which one&nbsp; learns first that its plan is wrong? Option A,&nbsp;&nbsp;

- [00:12:32](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=752) the team with the most detailed plan. Option&nbsp; B, the team with the most meetings. Option C,&nbsp;&nbsp;

- [00:12:38](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=758) the team that inspects something usable&nbsp; first. Pause and choose. A detailed plan&nbsp;&nbsp;

- [00:12:45](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=765) and many meetings both feel like progress. What&nbsp; actually tells a team it is wrong is something&nbsp;&nbsp;

- [00:12:51](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=771) real to look at. I click Step to compare the&nbsp; rows. Row 1, how each coordinates. Plan-driven:&nbsp;&nbsp;

- [00:12:58](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=778) a plan agreed up front, and each stage hands&nbsp; its result to the next. Scrum: a Sprint Goal,&nbsp;&nbsp;

- [00:13:05](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=785) for a Sprint of 1 month or less. Kanban: a defined&nbsp; workflow with explicit policies, and a controlled&nbsp;&nbsp;

- [00:13:13](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=793) number of items in progress. 3 different ways to&nbsp; decide what happens next. I click Step. Row 2,&nbsp;&nbsp;

- [00:13:20](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=800) what each makes visible. The plan, its milestones&nbsp; and each handoff. The Product Backlog, the Sprint&nbsp;&nbsp;

- [00:13:27](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=807) Goal and the Increment. And for Kanban, where&nbsp; each item is, how long it has aged, and where&nbsp;&nbsp;

- [00:13:34](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=814) work waits. Below, Scrum names 3 accountabilities:&nbsp; the Product Owner for value, the Scrum Master for&nbsp;&nbsp;

- [00:13:41](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=821) how well Scrum works, and the Developers for&nbsp; the work. They are where these decisions become&nbsp;&nbsp;

- [00:13:45](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=825) visible, not job titles. So visibility differs:&nbsp; a plan shows commitments, a Sprint shows a goal&nbsp;&nbsp;

- [00:13:54](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=834) and a usable result, and a flow board shows&nbsp; waiting work. I click Step. Row 3 is the heart&nbsp;&nbsp;

- [00:14:01](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=841) of this scene: when feedback arrives. Plan-driven&nbsp; work gets it at planned milestones and handoffs,&nbsp;&nbsp;

- [00:14:07](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=847) often late, when much is already built. In&nbsp; Scrum, the Sprint Review inspects the Increment,&nbsp;&nbsp;

- [00:14:13](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=853) and the Retrospective inspects how the team&nbsp; works. In Kanban, feedback comes continuously,&nbsp;&nbsp;

- [00:14:19](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=859) from flow measures and delivered items. Notice&nbsp; the pattern: in each approach, feedback comes from&nbsp;&nbsp;

- [00:14:25](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=865) something delivered and inspected. A Sprint Review&nbsp; with no usable Increment has nothing to inspect. I&nbsp;&nbsp;

- [00:14:31](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=871) click Step. Row 4, what stays open to change. In&nbsp; plan-driven work, little, once the handoffs have&nbsp;&nbsp;

- [00:14:39](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=879) started. In Scrum, the next Sprint Goal and&nbsp; the order of the Product Backlog. In Kanban,&nbsp;&nbsp;

- [00:14:45](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=885) which item to pull next, and the workflow&nbsp; policies themselves. An early decision that stays&nbsp;&nbsp;

- [00:14:51](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=891) reversible is cheaper to get wrong. I click Step.&nbsp; Row 5, where each one is strongest. Plan-driven&nbsp;&nbsp;

- [00:14:59](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=899) coordination is strongest for a costly external&nbsp; integration, or a required evidence handoff,&nbsp;&nbsp;

- [00:15:06](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=906) where an agreed date matters. Scrum is strongest&nbsp; for a product goal whose details are learned from&nbsp;&nbsp;

- [00:15:12](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=912) each usable Increment. Kanban is strongest for&nbsp; a steady stream of items whose arrival times are&nbsp;&nbsp;

- [00:15:18](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=918) unknown. And there is another way to learn before&nbsp; committing, in any of the 3: an early prototype,&nbsp;&nbsp;

- [00:15:24](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=924) or a risk investigation. I click Step. A meeting&nbsp; alone is not feedback: a review with nothing&nbsp;&nbsp;

- [00:15:31](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=931) usable to inspect, or a board nobody pulls&nbsp; from, changes no decision. That is a ritual,&nbsp;&nbsp;

- [00:15:37](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=937) not a feedback loop. The principle: choose&nbsp; coordination practices for the uncertainty&nbsp;&nbsp;

- [00:15:42](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=942) and constraints of the work, not for their&nbsp; labels. In short, pick practices for the work,&nbsp;&nbsp;

- [00:15:48](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=948) not the name. Now I change the work itself.&nbsp; I click Incidents: support reports arrive at&nbsp;&nbsp;

- [00:15:55](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=955) unknown times, some urgent, instead of 1 planned&nbsp; capability. Which approach wins now? Option A,&nbsp;&nbsp;

- [00:16:03](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=963) plan for them. Option B, wait for the next Sprint.&nbsp; Option C, none by name, each needs a policy. Pause&nbsp;&nbsp;

- [00:16:10](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=970) and think. Nobody can plan the arrival of an&nbsp; incident that has not happened yet, and waiting&nbsp;&nbsp;

- [00:16:18](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=978) a whole Sprint is too long for an urgent one.&nbsp; I click Step. What still helps. Plan-driven:&nbsp;&nbsp;

- [00:16:26](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=986) the fixed parts, such as an agreed date for&nbsp; the external integration. Scrum: the Sprint&nbsp;&nbsp;

- [00:16:32](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=992) Goal keeps the planned work visible. Kanban:&nbsp; arrivals join a visible queue, and the limit&nbsp;&nbsp;

- [00:16:39](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=999) on items in progress protects the work already&nbsp; started. I click Step. What each must revise:&nbsp;&nbsp;

- [00:16:46](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1006) plan-driven work cannot schedule an arrival nobody&nbsp; knows yet. Scrum needs a policy for urgent work,&nbsp;&nbsp;

- [00:16:53](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1013) including when the Product Owner renegotiates the&nbsp; goal. Kanban: an explicit policy for urgent items,&nbsp;&nbsp;

- [00:17:00](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1020) and a limit on how many run at once. Every&nbsp; column changed its policy. I click Step. No&nbsp;&nbsp;

- [00:17:07](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1027) universal winner. Each approach needs a revised&nbsp; policy, and the question is what the work needs:&nbsp;&nbsp;

- [00:17:13](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1033) when feedback arrives, and which decisions can&nbsp; still change. So choose coordination practices&nbsp;&nbsp;

- [00:17:19](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1039) for the uncertainty and constraints of the work,&nbsp; not for their labels. Now let's watch work flow&nbsp;&nbsp;

- [00:17:26](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1046) through a board. Next page. The third scene is&nbsp; an anchor, and it is the board from the opening,&nbsp;&nbsp;

- [00:17:34](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1054) run round by round. Its title asks: make one stage&nbsp; faster, does the work finish sooner? Across the&nbsp;&nbsp;

- [00:17:42](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1062) top, the 5 columns: Ready, Implementing, Waiting&nbsp; for review, Review and Done. Below them, the names&nbsp;&nbsp;

- [00:17:49](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1069) of the 8 cards, a chart of the rounds, and a table&nbsp; of the same numbers. Round 0: 8 cards requested,&nbsp;&nbsp;

- [00:17:56](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1076) none started. Implementation takes 2 cards per&nbsp; round, review takes 1, and a card implemented in&nbsp;&nbsp;

- [00:18:03](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1083) a round joins the review queue for the next round.&nbsp; Decide first. Implementation finishes 2 cards per&nbsp;&nbsp;

- [00:18:09](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1089) round and review 1. Where will the next unfinished&nbsp; card wait? Option A, in Ready. Option B, in the&nbsp;&nbsp;

- [00:18:17](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1097) review queue. Option C, nowhere: both stations&nbsp; keep up. Pause and choose. 2 cards go in every&nbsp;&nbsp;

- [00:18:24](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1104) round and only 1 comes out, so the numbers already&nbsp; tell you something. Let's watch it happen. I click&nbsp;&nbsp;

- [00:18:30](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1110) Step. Round 1. Implementation takes W01 and W02;&nbsp; they sit in its 2 slots for this round. Review is&nbsp;&nbsp;

- [00:18:41](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1121) idle, because nothing was waiting when the&nbsp; round began. Those 2 cards now wait for review,&nbsp;&nbsp;

- [00:18:47](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1127) and they can be reviewed only in the next round.&nbsp; The table and the chart record round 1: 2 waiting,&nbsp;&nbsp;

- [00:18:53](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1133) none done. I click Step. Round 2. Review finishes&nbsp; W01, its 1 card for the round. Implementation&nbsp;&nbsp;

- [00:19:02](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1142) adds W03 and W04. 2 in, 1 out: now 3 cards wait.&nbsp; Look at the chart: the yellow line is the queue,&nbsp;&nbsp;

- [00:19:12](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1152) the green line is done, and the dashed blue line&nbsp; counts cards started. Started races ahead of done.&nbsp;&nbsp;

- [00:19:18](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1158) I click Step. Round 3. W02 is done, and W05 and&nbsp; W06 join the queue. 6 started, 2 done, 4 waiting.&nbsp;&nbsp;

- [00:19:29](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1169) I click Step. Round 4, the board of the opening.&nbsp; All 8 cards are started and only 3 are done. 5&nbsp;&nbsp;

- [00:19:38](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1178) cards wait for review, and both stations were busy&nbsp; in every round. This is where busy people and fast&nbsp;&nbsp;

- [00:19:45](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1185) delivery come apart. Implementation looks finished&nbsp; with its work, but nobody outside the team can use&nbsp;&nbsp;

- [00:19:51](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1191) 5 of those cards yet. I click Step. Round 5.&nbsp; Nothing is left to start, so implementation is&nbsp;&nbsp;

- [00:19:59](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1199) idle. Review still finishes 1 card per round,&nbsp; and 4 cards wait. I keep stepping. Round 6. W05,&nbsp;&nbsp;

- [00:20:08](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1208) accessible feedback, is finally done, 3 rounds&nbsp; after its developer finished it. The queue shrinks&nbsp;&nbsp;

- [00:20:14](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1214) 1 card per round, at review's pace. Step. Round&nbsp; 7: 2 cards wait, and 6 are done. Round 8: I step&nbsp;&nbsp;

- [00:20:24](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1224) again, and only 1 card waits. Round 9: I click&nbsp; Step, and W08 is done. Implementation finished its&nbsp;&nbsp;

- [00:20:33](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1233) part in round 4, but the board finished in round&nbsp; 9. Review set the pace. Count it on the table:&nbsp;&nbsp;

- [00:20:40](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1240) once review was busy, done grew by exactly 1 card&nbsp; per round. The limiting stage decided when the&nbsp;&nbsp;

- [00:20:47](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1247) whole board finished. Now the tempting fix: make&nbsp; implementation faster. I click Implementation 4,&nbsp;&nbsp;

- [00:20:55](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1255) and the board starts again with only that 1&nbsp; condition changed. Implementation now finishes 4&nbsp;&nbsp;

- [00:21:02](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1262) cards per round. Review still finishes 1. The&nbsp; dotted lines on the chart are the baseline,&nbsp;&nbsp;

- [00:21:08](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1268) kept for comparison. When is the last card done?&nbsp; Option A, round 5, about twice as soon. Option B,&nbsp;&nbsp;

- [00:21:16](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1276) round 9, as before. Option C, round 8, a little&nbsp; sooner. Pause and decide. This time I use a&nbsp;&nbsp;

- [00:21:23](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1283) different control. The Run button, next to Step,&nbsp; advances the model by itself, 1 round every second&nbsp;&nbsp;

- [00:21:30](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1290) and a half, until the last round. I click Run now,&nbsp; and I just watch. The yellow line climbs: 4 cards&nbsp;&nbsp;

- [00:21:37](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1297) start in round 1, all 8 in round 2. Then the queue&nbsp; drains 1 card per round, while the green line of&nbsp;&nbsp;

- [00:21:45](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1305) done climbs as slowly as before. Done in round&nbsp; 9, exactly as before. Doubling implementation&nbsp;&nbsp;

- [00:21:52](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1312) did not double completion, because review still&nbsp; finishes 1 card per round. The only thing that&nbsp;&nbsp;

- [00:21:57](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1317) grew was the queue, to 7 cards at its peak. Look&nbsp; at the dotted baseline and the solid line of done:&nbsp;&nbsp;

- [00:22:05](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1325) they lie on top of each other. More activity at&nbsp; 1 stage, and not one card sooner for the people&nbsp;&nbsp;

- [00:22:12](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1332) waiting. The principle: local activity is not the&nbsp; same as system throughput. Improve the limiting&nbsp;&nbsp;

- [00:22:18](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1338) flow, not merely the busiest-looking stage.&nbsp; In short, speed up the step that limits flow.&nbsp;&nbsp;

- [00:22:25](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1345) So let's relieve the real limit instead. I click&nbsp; Review 2: implementation is back at 2 per round,&nbsp;&nbsp;

- [00:22:31](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1351) and review now finishes 2. When is everything&nbsp; done now? Option A, round 9. Option B,&nbsp;&nbsp;

- [00:22:38](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1358) round 5. Option C, round 3. Pause and work it out&nbsp; from the capacities. Implementation still needs 4&nbsp;&nbsp;

- [00:22:46](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1366) rounds to start 8 cards at 2 per round, and review&nbsp; follows 1 round behind. I step through it round&nbsp;&nbsp;

- [00:22:53](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1373) by round. I click Step. Round 1: W01 and W02 are&nbsp; implemented, and review waits for its first cards,&nbsp;&nbsp;

- [00:23:02](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1382) just as before. Step. Round 2: review finishes&nbsp; both W01 and W02, and 2 new cards arrive.&nbsp;&nbsp;

- [00:23:11](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1391) The queue holds at 2. Step. Round 3: 4 done, 2&nbsp; waiting. 2 cards come in and 2 go out every round,&nbsp;&nbsp;

- [00:23:21](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1401) so the queue never grows. Step. Round 4: 6 are&nbsp; done, implementation has now started all 8 cards,&nbsp;&nbsp;

- [00:23:30](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1410) and Ready is empty. I step once more. Done in&nbsp; round 5 instead of round 9. The review queue&nbsp;&nbsp;

- [00:23:39](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1419) never held more than 2 cards. Relieving the real&nbsp; constraint moved the whole board forward. And look&nbsp;&nbsp;

- [00:23:47](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1427) where the limit went: implementation, at 2 per&nbsp; round, now sets the pace. Relieve one limit and&nbsp;&nbsp;

- [00:23:53](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1433) the next one appears, so you keep looking at&nbsp; the flow. Improve the limiting flow, not the&nbsp;&nbsp;

- [00:23:59](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1439) busiest-looking stage. Next, the clocks behind&nbsp; all that waiting. I click the next page button.&nbsp;&nbsp;

- [00:24:07](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1447) The fourth scene is a bridge, and its title asks:&nbsp; which clock does the person who asked experience?&nbsp;&nbsp;

- [00:24:14](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1454) Each row is 1 card of the baseline board. The bars&nbsp; show where each card spends its rounds: the dashed&nbsp;&nbsp;

- [00:24:22](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1462) line is waiting in Ready, blue is implementing,&nbsp; the hatched yellow is waiting for review,&nbsp;&nbsp;

- [00:24:28](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1468) and green is review. The legend below repeats&nbsp; it. Someone asked for W08, support diagnosis, at&nbsp;&nbsp;

- [00:24:35](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1475) round 0. Which clock do they experience? Option A,&nbsp; from when the team starts W08. Option B, from the&nbsp;&nbsp;

- [00:24:44](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1484) request to the finished change. Option C, only the&nbsp; time W08 spends in review. Pause and decide which&nbsp;&nbsp;

- [00:24:52](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1492) clock matters to that person. From their side, the&nbsp; waiting started the moment they asked, whatever&nbsp;&nbsp;

- [00:25:00](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1500) the team was doing. Let me put markers on every&nbsp; card. I click Step. 3 markers per card. The circle&nbsp;&nbsp;

- [00:25:08](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1508) is when it was asked for, and every card was&nbsp; asked for at 0. The blue bar is when work started,&nbsp;&nbsp;

- [00:25:14](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1514) and the green diamond is when it finished.&nbsp; W08 starts at 3 and finishes at 9. The whole&nbsp;&nbsp;

- [00:25:21](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1521) row is highlighted, because we follow this 1 card.&nbsp; I click Step. From the request to the finish:&nbsp;&nbsp;

- [00:25:28](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1528) 9 rounds for W08. This is the lead time, the clock&nbsp; of the person who asked. It runs from the moment&nbsp;&nbsp;

- [00:25:35](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1535) they asked. The lead time column now shows it for&nbsp; every card: 2 rounds for W01, up to 9 for W08. I&nbsp;&nbsp;

- [00:25:44](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1544) click Step. From the declared start to the finish:&nbsp; 6 rounds. This is the cycle time, the team's&nbsp;&nbsp;

- [00:25:51](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1551) clock. It starts when implementation begins, a&nbsp; boundary the team declares. 2 clocks for 1 card:&nbsp;&nbsp;

- [00:25:58](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1558) 9 rounds for the person, 6 for the team. The cycle&nbsp; time column holds the team's clock for every card.&nbsp;&nbsp;

- [00:26:05](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1565) I click Step. Where did the other 3 rounds go?&nbsp; W08 waited in Ready, before anyone started it:&nbsp;&nbsp;

- [00:26:13](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1573) inside its lead time, outside its cycle&nbsp; time. Inside the cycle time it waited too:&nbsp;&nbsp;

- [00:26:19](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1579) 4 rounds for review, the hatched part. On average,&nbsp; cycle time is 4 rounds and lead time is 5.5. Now a&nbsp;&nbsp;

- [00:26:27](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1587) change teams often make: limit work in progress.&nbsp; I click Limit 2: at most 2 cards may be started&nbsp;&nbsp;

- [00:26:35](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1595) and not yet finished. Demand stays the same:&nbsp; the same 8 cards, asked for at 0, with the same&nbsp;&nbsp;

- [00:26:42](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1602) capacities. A card starts only while fewer than 2&nbsp; cards are in progress. So what happens? Option A,&nbsp;&nbsp;

- [00:26:50](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1610) both clocks get shorter. Option B, cycle time&nbsp; shrinks and lead time stays the same. Option C,&nbsp;&nbsp;

- [00:26:57](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1617) neither clock changes. Pause and decide. Before&nbsp; the answer, remember where W08 started without&nbsp;&nbsp;

- [00:27:05](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1625) the limit: at round 3. I click Step to apply the&nbsp; limit. Starts spread out. W08 now starts at 6, and&nbsp;&nbsp;

- [00:27:14](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1634) at most 2 cards are in progress at once, instead&nbsp; of 5. The limit holds cards back in Ready. Look at&nbsp;&nbsp;

- [00:27:22](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1642) the finish diamonds: they sit exactly where they&nbsp; were before. Keep that in mind. I click Step. Work&nbsp;&nbsp;

- [00:27:29](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1649) item age: for a started card that is not finished,&nbsp; the time since it started. At the end of round 6,&nbsp;&nbsp;

- [00:27:35](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1655) the oldest started card is 2 rounds old, not 4.&nbsp; That looks better inside the team. But W08 has&nbsp;&nbsp;

- [00:27:43](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1663) already waited 6 rounds in Ready, outside every&nbsp; clock the team measures. I click Step. Cycle time&nbsp;&nbsp;

- [00:27:51](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1671) falls: W08 takes 3 rounds from start to finish,&nbsp; and the average drops from 4 to 2.9 rounds. On&nbsp;&nbsp;

- [00:28:00](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1680) a report of cycle time, that looks like a much&nbsp; faster team. Now look at the other clock, the one&nbsp;&nbsp;

- [00:28:06](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1686) the person experiences. I click Step. Lead time&nbsp; is unchanged: W08 still finishes in round 9, and&nbsp;&nbsp;

- [00:28:14](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1694) every card finishes in the same round as before.&nbsp; The limit moved the waiting outside the cycle&nbsp;&nbsp;

- [00:28:20](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1700) time boundary. A limit can make queues visible and&nbsp; protect focus, but here it served nobody sooner.&nbsp;&nbsp;

- [00:28:27](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1707) The principle: timing metrics are meaningful&nbsp; only when their boundaries and excluded waiting&nbsp;&nbsp;

- [00:28:32](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1712) are explicit. In short, say where each clock&nbsp; starts and stops. Next, a number that everyone&nbsp;&nbsp;

- [00:28:39](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1719) plans around. I click the next page button. The&nbsp; fifth scene is a bridge, and its title asks:&nbsp;&nbsp;

- [00:28:47](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1727) three days, effort, elapsed time or a promise? It&nbsp; starts from 1 card, W03, cancellation ownership.&nbsp;&nbsp;

- [00:28:56](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1736) The change is small to describe: only the owner&nbsp; may cancel a future confirmed booking, which is&nbsp;&nbsp;

- [00:29:02](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1742) rule R-03. The team says it will take three days.&nbsp; Decide first: what does three days mean? Option A,&nbsp;&nbsp;

- [00:29:09](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1749) three days of one person working on it. Option B,&nbsp; finished three calendar days from now. Option C,&nbsp;&nbsp;

- [00:29:16](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1756) a promise others plan around. Pause and choose.&nbsp; The number alone cannot tell you, and each reading&nbsp;&nbsp;

- [00:29:25](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1765) leads people to plan differently. I click Step.&nbsp; 3 meanings, 3 different numbers. Effort is the&nbsp;&nbsp;

- [00:29:32](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1772) working time of 1 person. Elapsed time is calendar&nbsp; time until it is finished. And a commitment is a&nbsp;&nbsp;

- [00:29:38](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1778) promise that others build their plans on. Three&nbsp; days of effort can easily take 6 calendar days,&nbsp;&nbsp;

- [00:29:45](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1785) and neither of them is a commitment until&nbsp; someone says so. Let's look behind the&nbsp;&nbsp;

- [00:29:49](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1789) number. I click Step. Behind the number is known&nbsp; work: the ownership check before a cancellation,&nbsp;&nbsp;

- [00:29:57](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1797) the denial message for another member, and checks&nbsp; for the 4 cancellation cases. And 2 dependencies,&nbsp;&nbsp;

- [00:30:04](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1804) in yellow: the identity interface, which&nbsp; tells the change who is asking, and review,&nbsp;&nbsp;

- [00:30:10](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1810) which finishes 1 card per round, as on the board.&nbsp; 1 question is still open: how the identity service&nbsp;&nbsp;

- [00:30:18](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1818) names a member. Every one of these can stretch the&nbsp; calendar without adding any effort. I click Step.&nbsp;&nbsp;

- [00:30:26](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1826) Now evidence instead of a guess: 5 earlier&nbsp; changes of similar size. They took 2, 3, 3,&nbsp;&nbsp;

- [00:30:32](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1832) 4 and 6 working days, from start to done. 3 of the&nbsp; 5 took 3 to 4 days. One took 2, and one took 6,&nbsp;&nbsp;

- [00:30:41](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1841) when review was busy. A single number hides that&nbsp; spread completely. I click Step. With its basis,&nbsp;&nbsp;

- [00:30:49](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1849) the estimate becomes: 3 to 4 days elapsed, and&nbsp; 1 to 2 days of effort, if the identity interface&nbsp;&nbsp;

- [00:30:55](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1855) is agreed. The range sits beside the single&nbsp; number. This range summarizes 5 real examples,&nbsp;&nbsp;

- [00:31:03](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1863) and it names the assumption it rests on: the&nbsp; identity interface is agreed. I click Step.&nbsp;&nbsp;

- [00:31:10](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1870) And the estimate is only part of the cost. Doing&nbsp; the change takes 1 to 2 days of effort. Waiting&nbsp;&nbsp;

- [00:31:17](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1877) is elapsed time, not effort: the review queue and&nbsp; the identity decision. Afterwards comes continuing&nbsp;&nbsp;

- [00:31:23](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1883) support: questions about denied cancellations, and&nbsp; updates whenever the identity interface changes.&nbsp;&nbsp;

- [00:31:29](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1889) That cost continues long after the estimate&nbsp; ends. The principle: an estimate is a conditional&nbsp;&nbsp;

- [00:31:35](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1895) statement whose assumptions should travel with&nbsp; it. In short, state what the number assumes. Now&nbsp;&nbsp;

- [00:31:42](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1902) I change exactly 1 assumption, the one the range&nbsp; rests on. I click Interface open: the identity&nbsp;&nbsp;

- [00:31:49](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1909) interface is not yet agreed. What should happen to&nbsp; the estimate? Option A, keep three days. Option B,&nbsp;&nbsp;

- [00:31:57](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1917) widen it, or state its condition. Option C, double&nbsp; it to be safe. Pause and decide. Doubling a number&nbsp;&nbsp;

- [00:32:06](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1926) is still a guess, and keeping it hides the risk.&nbsp; Let's see what the dependency does to the range.&nbsp;&nbsp;

- [00:32:12](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1932) I click Step. Until the interface is agreed,&nbsp; the change cannot finish, so the range widens&nbsp;&nbsp;

- [00:32:18](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1938) to 3 to 9 days. The red band on the chart shows&nbsp; how wide the uncertainty really is. A range this&nbsp;&nbsp;

- [00:32:26](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1946) wide is still honest: it tells everyone that the&nbsp; plan depends on a decision nobody has made yet.&nbsp;&nbsp;

- [00:32:32](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1952) I click Step. The other honest form is a qualified&nbsp; estimate: 3 to 4 days after the identity interface&nbsp;&nbsp;

- [00:32:41](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1961) is agreed. The condition travels with the number.&nbsp; Anyone who reads it knows what must happen first,&nbsp;&nbsp;

- [00:32:48](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1968) and when the number starts to count. I click&nbsp; Step. Now the value of resolving the uncertainty:&nbsp;&nbsp;

- [00:32:56](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1976) a half-day conversation with the identity&nbsp; team narrows 3 to 9 days back to 3 to 4.&nbsp;&nbsp;

- [00:33:02](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1982) Half a day of talking is worth more than any&nbsp; amount of careful guessing about the same unknown.&nbsp;&nbsp;

- [00:33:08](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1988) I click Step. Finally, the trigger: revise the&nbsp; estimate when the identity interface is agreed,&nbsp;&nbsp;

- [00:33:15](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=1995) or when review falls behind. An estimate that says&nbsp; when to revise it stays useful. An estimate is a&nbsp;&nbsp;

- [00:33:23](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2003) conditional statement whose assumptions travel&nbsp; with it. Next: what should the team do first?&nbsp;&nbsp;

- [00:33:28](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2008) I click the next page button. The sixth scene&nbsp; is an anchor, and its title asks: what should&nbsp;&nbsp;

- [00:33:36](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2016) the team learn before committing more work? 3&nbsp; candidate next steps, judged on 5 criteria in&nbsp;&nbsp;

- [00:33:43](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2023) words, not invented numbers. The criteria are the&nbsp; column heads: impact, uncertainty, reversibility,&nbsp;&nbsp;

- [00:33:50](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2030) cost of delay, and information gained. Then what&nbsp; each step would clarify, and what failure would&nbsp;&nbsp;

- [00:33:56](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2036) cost. Decide first: what should the team learn&nbsp; before it commits more work? Option A, the visual&nbsp;&nbsp;

- [00:34:03](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2043) refinement, quick and visible. Option B, show that&nbsp; simultaneous bookings cannot overlap. Option C,&nbsp;&nbsp;

- [00:34:11](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2051) investigate the unclear identity dependency. Pause&nbsp; and choose. The easy, visible option is tempting,&nbsp;&nbsp;

- [00:34:19](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2059) because everyone can see it. Let's judge each&nbsp; row on the same 5 criteria. I click Step. Row 1,&nbsp;&nbsp;

- [00:34:27](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2067) the visual refinement: low impact,&nbsp; low uncertainty, easy to reverse,&nbsp;&nbsp;

- [00:34:32](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2072) a low cost of delay, and little information&nbsp; gained. It clarifies how the booking page looks,&nbsp;&nbsp;

- [00:34:39](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2079) and nothing about the rules. If it goes wrong, the&nbsp; cost is small and easy to change later. Pleasant,&nbsp;&nbsp;

- [00:34:45](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2085) but it teaches little. I click Step. Row 2: show&nbsp; that simultaneous bookings cannot overlap. High&nbsp;&nbsp;

- [00:34:53](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2093) impact and high uncertainty: 2 requests for 1 room&nbsp; can arrive at the same moment, and R-01 must still&nbsp;&nbsp;

- [00:35:00](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2100) hold. Medium reversibility, a high cost of delay,&nbsp; because every later booking feature relies on it,&nbsp;&nbsp;

- [00:35:07](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2107) and a large information gain. If it goes wrong,&nbsp; 2 people arrive for 1 room. I click Step. Row 3:&nbsp;&nbsp;

- [00:35:15](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2115) investigate the unclear identity dependency.&nbsp; High impact and high uncertainty again,&nbsp;&nbsp;

- [00:35:20](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2120) because R-03 depends on who is asking, and nobody&nbsp; knows yet how the identity service names a member.&nbsp;&nbsp;

- [00:35:27](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2127) Its reversibility is low if the guess is wrong: a&nbsp; wrong identity reference would be built into the&nbsp;&nbsp;

- [00:35:33](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2133) cancellation rule. A medium cost of delay, and a&nbsp; large information gain. I click Step. Each step&nbsp;&nbsp;

- [00:35:40](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2140) can also be chosen 4 ways. Investigate: a short,&nbsp; bounded look before committing. Implement: build&nbsp;&nbsp;

- [00:35:47](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2147) now on the current assumptions. Reduce scope: ship&nbsp; owner cancellation first, and staff actions later.&nbsp;&nbsp;

- [00:35:53](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2153) And defer: leave the visual refinement until the&nbsp; rules are settled. I click Step. The baseline&nbsp;&nbsp;

- [00:36:00](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2160) decision: first, show that simultaneous bookings&nbsp; cannot overlap. It has the highest cost of delay&nbsp;&nbsp;

- [00:36:07](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2167) and a large information gain, and the identity&nbsp; choice can still be corrected. Then investigate&nbsp;&nbsp;

- [00:36:13](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2173) the identity dependency. And the visual refinement&nbsp; waits. The value it would have delivered now&nbsp;&nbsp;

- [00:36:19](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2179) is the opportunity cost of this choice, and no&nbsp; invented money figure is needed. Now 1 condition&nbsp;&nbsp;

- [00:36:26](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2186) changes, and only 1: reversibility. I click&nbsp; Hard to reverse: the temporary identity choice&nbsp;&nbsp;

- [00:36:33](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2193) becomes a difficult data migration. The identity&nbsp; choice will be stored in every booking record,&nbsp;&nbsp;

- [00:36:39](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2199) so changing it later means migrating&nbsp; data. What changes? Option A, nothing,&nbsp;&nbsp;

- [00:36:46](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2206) keep the order. Option B, seek evidence on&nbsp; identity before building on it. Option C,&nbsp;&nbsp;

- [00:36:53](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2213) skip the investigation to save time. Pause and&nbsp; decide. The other 4 criteria of the identity row&nbsp;&nbsp;

- [00:37:00](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2220) stay exactly as they were. Watch the one cell that&nbsp; moves. I click Step. Reversibility of the identity&nbsp;&nbsp;

- [00:37:08](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2228) row drops to very low, in red: changing it means&nbsp; migrating every booking record. Nothing else in&nbsp;&nbsp;

- [00:37:16](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2236) the table changed. A hard-to-reverse choice is&nbsp; exactly where extra evidence pays for itself,&nbsp;&nbsp;

- [00:37:22](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2242) because a mistake would be copied into every&nbsp; record. I click Step. The decision changes:&nbsp;&nbsp;

- [00:37:29](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2249) first, investigate the unclear identity&nbsp; dependency, then show that bookings cannot&nbsp;&nbsp;

- [00:37:34](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2254) overlap. A hard-to-reverse choice deserves more&nbsp; evidence before work builds on it. Same options,&nbsp;&nbsp;

- [00:37:40](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2260) same impact, same uncertainty. Only reversibility&nbsp; changed, and it was enough to change the order. I&nbsp;&nbsp;

- [00:37:47](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2267) click Step. And a warning about small estimates.&nbsp; A quick identity workaround now has the smallest&nbsp;&nbsp;

- [00:37:54](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2274) effort, no waiting, and a low opportunity cost&nbsp; right now. But its continuing support is high,&nbsp;&nbsp;

- [00:38:01](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2281) and its exit cost is high: a migration of every&nbsp; booking record. The smallest implementation&nbsp;&nbsp;

- [00:38:07](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2287) estimate can be the most expensive choice over&nbsp; the change's life. I click Step. What remains&nbsp;&nbsp;

- [00:38:14](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2294) uncertain is still named: how the identity service&nbsp; names a member, until the investigation reports. A&nbsp;&nbsp;

- [00:38:21](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2301) good decision table keeps its open questions&nbsp; visible. The principle: prioritize not only&nbsp;&nbsp;

- [00:38:27](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2307) output, but also the decisions and uncertainties&nbsp; that could make later work wasteful. In short,&nbsp;&nbsp;

- [00:38:33](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2313) learn what could waste later work. Next page. The&nbsp; seventh scene is a bridge, and its title asks: the&nbsp;&nbsp;

- [00:38:42](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2322) code runs, is the cancellation change done? The&nbsp; card on the left is W03, cancellation ownership.&nbsp;&nbsp;

- [00:38:50](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2330) It is coded, and 1 case already runs: Ari, U-01,&nbsp; cancels B-001 at 09:00, and it is allowed. That&nbsp;&nbsp;

- [00:38:58](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2338) is the happy path. Is the change done? Option A,&nbsp; yes, the code runs. Option B, not until the other&nbsp;&nbsp;

- [00:39:06](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2346) R-03 cases behave as required. Option C, yes, once&nbsp; it is merged. Pause and choose. Running code tells&nbsp;&nbsp;

- [00:39:14](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2354) you 1 case works, and R-03 has more cases than&nbsp; that. I click Step to try the next one. Next case:&nbsp;&nbsp;

- [00:39:21](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2361) Bo, U-02, cancels Ari's booking B-001. R-03 says&nbsp; denied. The change says allowed, with a red cross.&nbsp;&nbsp;

- [00:39:29](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2369) The ownership check is missing. The code runs, and&nbsp; it does the wrong thing for a case nobody tried.&nbsp;&nbsp;

- [00:39:34](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2374) The status chip now says happy path only. I click&nbsp; Step. And there is a second gap. After Cancel, the&nbsp;&nbsp;

- [00:39:43](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2383) screen shows no status message at all. R-05 says&nbsp; people must perceive meaningful status, so Ari&nbsp;&nbsp;

- [00:39:50](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2390) cannot tell whether it worked. 2 missing pieces,&nbsp; both invisible if you only run the happy path. So&nbsp;&nbsp;

- [00:39:56](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2396) what should done mean for this team? I click Step.&nbsp; The team's completion policy, sized to its risk,&nbsp;&nbsp;

- [00:40:04](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2404) lists 5 kinds of evidence. The first, intended&nbsp; behavior, is missing: the ownership check. Review&nbsp;&nbsp;

- [00:40:10](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2410) means another developer read the change. Checks&nbsp; means automated checks run on every change.&nbsp;&nbsp;

- [00:40:16](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2416) Operability means a denied cancellation is logged&nbsp; with its reason. And documentation is missing:&nbsp;&nbsp;

- [00:40:22](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2422) the success and denial messages people see. 2 red&nbsp; crosses, 2 gaps we found by trying cases. I click&nbsp;&nbsp;

- [00:40:29](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2429) Step. Now the ownership check and the message are&nbsp; fixed. All 5 badges are green, and the status says&nbsp;&nbsp;

- [00:40:37](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2437) ready to rely on, not only coded. The cases table&nbsp; grew too: Bo is denied, Ari at 10:00 is denied&nbsp;&nbsp;

- [00:40:44](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2444) because the booking has started, and a request&nbsp; that is not signed in is denied. And the screen&nbsp;&nbsp;

- [00:40:51](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2451) now says: B-001 is cancelled, the room is free&nbsp; again. Ari knows it worked. I click Step. One&nbsp;&nbsp;

- [00:40:59](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2459) more distinction. Acceptance examples belong to 1&nbsp; requirement: the R-03 cases above. The completion&nbsp;&nbsp;

- [00:41:05](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2465) policy applies to every change the team calls&nbsp; done. In Scrum, that shared policy is called the&nbsp;&nbsp;

- [00:41:11](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2471) Definition of Done: a description of the state&nbsp; an Increment must reach to meet the quality the&nbsp;&nbsp;

- [00:41:18](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2478) product needs. But should every change carry the&nbsp; same weight? I click Wording fix: a typo fixed in&nbsp;&nbsp;

- [00:41:24](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2484) an internal log label, with no behavior change.&nbsp; Does it need the same evidence? Option A, yes,&nbsp;&nbsp;

- [00:41:31](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2491) 1 checklist, all of it, every time. Option B, the&nbsp; same policy, only the relevant evidence. Option C,&nbsp;&nbsp;

- [00:41:38](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2498) no evidence, it is only words. Pause and decide.&nbsp; Even a typo in a log label can break something:&nbsp;&nbsp;

- [00:41:46](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2506) a search, a dashboard, an alert. Let's see what&nbsp; is relevant. I click Step. Intended behavior:&nbsp;&nbsp;

- [00:41:53](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2513) no behavior changes, so there is nothing new to&nbsp; accept. Review: 1 reader checks the new wording.&nbsp;&nbsp;

- [00:41:59](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2519) Checks: the existing checks still pass. The&nbsp; comparison on the right fills in as we go:&nbsp;&nbsp;

- [00:42:05](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2525) the cancellation change on one side, the&nbsp; wording correction on the other. I click Step.&nbsp;&nbsp;

- [00:42:11](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2531) Documentation: the corrected label is the change&nbsp; itself. And operability, the interesting one:&nbsp;&nbsp;

- [00:42:17](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2537) log searches that used the old label must still&nbsp; find it. So the small change still has a real&nbsp;&nbsp;

- [00:42:24](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2544) risk, and the policy found it, without demanding&nbsp; any ceremony that adds nothing. I click Step. 2&nbsp;&nbsp;

- [00:42:32](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2552) changes, 1 policy. The evidence fits each change:&nbsp; all 5 items for the cancellation, and a lighter,&nbsp;&nbsp;

- [00:42:39](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2559) relevant set for the wording fix. The principle:&nbsp; a shared completion policy should make quality&nbsp;&nbsp;

- [00:42:45](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2565) expectations visible and proportionate. In short,&nbsp; agree what done means, sized to the risk. Next&nbsp;&nbsp;

- [00:42:52](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2572) page. The last scene is a bridge, and its title&nbsp; asks: the review queue keeps growing, what should&nbsp;&nbsp;

- [00:43:01](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2581) change? The first box holds the observation,&nbsp; straight from the board. The review queue grows:&nbsp;&nbsp;

- [00:43:07](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2587) 5 cards wait at the end of round 4. The small line&nbsp; is the baseline queue from scene 3, peaking at 5.&nbsp;&nbsp;

- [00:43:15](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2595) What should the team do next? Option A, tell the&nbsp; reviewer to hurry. Option B, try a stated change&nbsp;&nbsp;

- [00:43:22](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2602) to the review step. Option C, stop starting new&nbsp; cards for good. Pause and choose. Notice that&nbsp;&nbsp;

- [00:43:30](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2610) option A is about a person, and option B is about&nbsp; the system. That difference matters more than it&nbsp;&nbsp;

- [00:43:38](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2618) seems. I click Step. The reviewer is too slow&nbsp; blames a person. The system view says: 2 cards&nbsp;&nbsp;

- [00:43:45](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2625) per round arrive at a review step that finishes&nbsp; 1. That is not a character flaw, it is arithmetic,&nbsp;&nbsp;

- [00:43:52](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2632) and we watched it happen on the board in scene 3.&nbsp; I click Step. Why keep the discussion blameless?&nbsp;&nbsp;

- [00:44:01](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2641) People report delays and mistakes honestly only&nbsp; where reporting them is safe. Blame teaches&nbsp;&nbsp;

- [00:44:07](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2647) people to hide the queue. Blameless discussion&nbsp; and psychological safety make the process data&nbsp;&nbsp;

- [00:44:13](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2653) trustworthy, and without trustworthy data, every&nbsp; process change is a guess. I click Step. Now the&nbsp;&nbsp;

- [00:44:20](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2660) change, stated like a hypothesis. The proposal:&nbsp; share review work, so a second developer reviews&nbsp;&nbsp;

- [00:44:27](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2667) and review takes 2 cards per round. The expected&nbsp; effect: the review queue stays at 2 or fewer,&nbsp;&nbsp;

- [00:44:34](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2674) and all 8 cards are done in round 5, just&nbsp; like the review 2 condition of scene 3. I&nbsp;&nbsp;

- [00:44:40](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2680) click Step. And before trying it, decide what&nbsp; would show it is wrong: the queue still grows,&nbsp;&nbsp;

- [00:44:46](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2686) or reviewed cards come back with problems. Also&nbsp; watch 1 side effect: issues missed in review.&nbsp;&nbsp;

- [00:44:53](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2693) 3 measures, before and after: the round in which&nbsp; all 8 are done, the longest review queue, and the&nbsp;&nbsp;

- [00:44:59](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2699) issues found after review. Before the change:&nbsp; 9, 5 and 1. I click Step. After the change:&nbsp;&nbsp;

- [00:45:06](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2706) done in round 5, the queue at most 2, and issues&nbsp; found after review unchanged at 1. The evidence&nbsp;&nbsp;

- [00:45:13](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2713) agrees with the expected effect. But a faster flow&nbsp; is not the whole story. I click Faster, shallower:&nbsp;&nbsp;

- [00:45:20](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2720) another team speeds review up by reading less&nbsp; carefully, and their board is also done in&nbsp;&nbsp;

- [00:45:25](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2725) round 5. Is that better? Option A, yes, the same&nbsp; speed up. Option B, look at quality and rework&nbsp;&nbsp;

- [00:45:32](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2732) first. Option C, yes, if nobody complains. Pause&nbsp; and decide. Remember the side effect we chose to&nbsp;&nbsp;

- [00:45:41](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2741) watch before the change: issues missed in review.&nbsp; I click Step. The new column: done in round 5,&nbsp;&nbsp;

- [00:45:48](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2748) queue at most 2, exactly like the careful version.&nbsp; But 4 issues were found after review, not 1. Flow&nbsp;&nbsp;

- [00:45:55](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2755) measures alone would call both versions a success.&nbsp; Only the quality measure tells them apart, and it&nbsp;&nbsp;

- [00:46:01](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2761) tells a different story. I click Step. 4 cards&nbsp; were reopened after review. Counting the rework,&nbsp;&nbsp;

- [00:46:09](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2769) the last card is done in round 7, not round 5.&nbsp; The fast review was slower in the end. A single&nbsp;&nbsp;

- [00:46:15](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2775) target number, like the round in which everything&nbsp; is done, would have rewarded the shallow review. I&nbsp;&nbsp;

- [00:46:21](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2781) click Step. So judge a process change on flow and&nbsp; quality together. When the results disagree with&nbsp;&nbsp;

- [00:46:29](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2789) the expected effect, change the explanation first,&nbsp; then the process. The principle: change a process&nbsp;&nbsp;

- [00:46:36](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2796) deliberately, observe its consequences, and revise&nbsp; the explanation when the evidence disagrees. In&nbsp;&nbsp;

- [00:46:43](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2803) short: try a change, watch its effects, revise.&nbsp; That was the last scene. Next, the 5 measures of&nbsp;&nbsp;

- [00:46:49](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2809) this lecture on 1 page. I click the next page&nbsp; button. This page brings 5 measures of 1 board&nbsp;&nbsp;

- [00:46:57](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2817) together, with where each one starts and stops, on&nbsp; 1 timeline: W08 in the baseline, asked for at 0,&nbsp;&nbsp;

- [00:47:05](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2825) started at 3, finished at 9. Each card below is 1&nbsp; measure. When I click one, its 2 boundaries light&nbsp;&nbsp;

- [00:47:14](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2834) up on the timeline. I click Work in progress.&nbsp; Work in progress: items started but not finished,&nbsp;&nbsp;

- [00:47:21](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2841) counted at a moment. On the board it was 5 at&nbsp; the end of round 4, and at most 2 with the limit.&nbsp;&nbsp;

- [00:47:28](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2848) Next, throughput, and I click it. Items finished&nbsp; per unit of time, counted at the finish line:&nbsp;&nbsp;

- [00:47:35](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2855) 1 card per round, once review was busy. Work item&nbsp; age, click. For an item not yet finished, from its&nbsp;&nbsp;

- [00:47:43](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2863) start to now. At the end of round 6, W08 was 3&nbsp; rounds old. Cycle time, click. From the declared&nbsp;&nbsp;

- [00:47:51](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2871) start to the finish: 6 rounds for W08, and 3 with&nbsp; the limit. And lead time, click. From the request&nbsp;&nbsp;

- [00:47:59](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2879) to the finish, the clock of the person who asked:&nbsp; 9 rounds, with or without the limit. The first 4&nbsp;&nbsp;

- [00:48:06](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2886) are the flow measures of the Kanban Guide. Lead&nbsp; time is the stakeholder clock this lecture adds,&nbsp;&nbsp;

- [00:48:12](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2892) because the waiting before the start is real&nbsp; waiting. A timing measure is only meaningful with&nbsp;&nbsp;

- [00:48:18](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2898) its 2 boundaries, and with the waiting it leaves&nbsp; out named. Now the principles and checks. Next&nbsp;&nbsp;

- [00:48:25](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2905) page. 8 principles, 1 per scene, and 6 checks.&nbsp; Principle 1: shorter feedback loops can expose&nbsp;&nbsp;

- [00:48:34](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2914) wrong assumptions earlier; useful increments&nbsp; must still make sense as a system. Principle 2:&nbsp;&nbsp;

- [00:48:41](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2921) choose coordination practices for the uncertainty&nbsp; and constraints of the work, not for their labels.&nbsp;&nbsp;

- [00:48:47](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2927) Principle 3: local activity is not the same as&nbsp; system throughput. Improve the limiting flow,&nbsp;&nbsp;

- [00:48:52](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2932) not merely the busiest-looking stage. Principle&nbsp; 4: timing metrics are meaningful only when their&nbsp;&nbsp;

- [00:48:58](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2938) boundaries and excluded waiting are explicit.&nbsp; Principle 5: an estimate is a conditional&nbsp;&nbsp;

- [00:49:05](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2945) statement whose assumptions should travel with&nbsp; it. Principle 6: prioritize not only output,&nbsp;&nbsp;

- [00:49:10](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2950) but also the decisions and uncertainties that&nbsp; could make later work wasteful. Principle 7:&nbsp;&nbsp;

- [00:49:17](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2957) a shared completion policy should make quality&nbsp; expectations visible and proportionate. Principle&nbsp;&nbsp;

- [00:49:22](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2962) 8: change a process deliberately, observe its&nbsp; consequences, and revise the explanation when&nbsp;&nbsp;

- [00:49:28](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2968) the evidence disagrees. Now the 6 checks. Decide&nbsp; your answer before I open each one. Question 1:&nbsp;&nbsp;

- [00:49:35](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2975) review processes 1 item per round. Will doubling&nbsp; implementation necessarily double completion? I&nbsp;&nbsp;

- [00:49:43](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2983) click it. No: review remains the limiting stage in&nbsp; the stated model, exactly what the Implementation&nbsp;&nbsp;

- [00:49:50](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2990) 4 condition of scene 3 showed. Question 2:&nbsp; what is the difference between iteration and&nbsp;&nbsp;

- [00:49:56](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=2996) increment? Click. Iteration revisits or refines&nbsp; understanding or a solution, and an increment&nbsp;&nbsp;

- [00:50:02](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3002) adds usable capability. Question 3: why might a&nbsp; risky assumption deserve attention before an easy&nbsp;&nbsp;

- [00:50:09](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3009) visible feature? Click. Resolving it can prevent&nbsp; later work from relying on a false premise.&nbsp;&nbsp;

- [00:50:15](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3015) Question 4: what should accompany a process&nbsp; improvement claim? Click. A baseline, a stated&nbsp;&nbsp;

- [00:50:20](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3020) change, a relevant outcome measure, and attention&nbsp; to quality or other side effects. Question 5:&nbsp;&nbsp;

- [00:50:27](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3027) why can the smallest implementation estimate still&nbsp; be the more expensive choice? Click. Waiting,&nbsp;&nbsp;

- [00:50:31](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3031) integration, continuing support, exit cost and&nbsp; displaced valuable work can change the lifecycle&nbsp;&nbsp;

- [00:50:38](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3038) comparison. Question 6 leaves room booking&nbsp; behind. A library team writes changes faster,&nbsp;&nbsp;

- [00:50:44](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3044) but maintainers can review no more than before.&nbsp; What should it inspect next? Think before I open&nbsp;&nbsp;

- [00:50:50](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3050) it. Click. Inspect waiting work, review capacity,&nbsp; accepted changes and rework. Faster drafting can&nbsp;&nbsp;

- [00:50:57](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3057) grow the queue without improving completion, so&nbsp; choose the next improvement from the constraint&nbsp;&nbsp;

- [00:51:02](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3062) and its quality consequences. That is the whole&nbsp; lecture in 1 example: the constraint, the queue,&nbsp;&nbsp;

- [00:51:08](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3068) and the side effect on quality. The principles&nbsp; carry across domains. Now the last page. What&nbsp;&nbsp;

- [00:51:16](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3076) carries forward, and where to read more. Week 5&nbsp; starts from this question: when one requirement&nbsp;&nbsp;

- [00:51:22](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3082) changes, which parts should need to change?&nbsp; Carried forward: 1 prioritized change, changing&nbsp;&nbsp;

- [00:51:29](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3089) a booking policy without causing widespread edits.&nbsp; And the board and its measures: where work waits,&nbsp;&nbsp;

- [00:51:35](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3095) and which clock a person experiences. And the&nbsp; open decisions: the identity interface, and&nbsp;&nbsp;

- [00:51:41](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3101) room closures, which stay an open need until week&nbsp; 14. Open items stay visible until someone decides&nbsp;&nbsp;

- [00:51:48](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3108) them. In practice, in 2026, boards and queues&nbsp; live in tools such as Jira, GitHub Projects,&nbsp;&nbsp;

- [00:51:54](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3114) Linear or Trello. Their reports chart the same&nbsp; measures we built by hand. The middle card lists&nbsp;&nbsp;

- [00:52:02](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3122) the terms of this lecture: batch, increment,&nbsp; iteration, feedback loop and bottleneck,&nbsp;&nbsp;

- [00:52:08](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3128) then work in progress, the work in progress limit,&nbsp; and throughput. Then work item age, cycle time and&nbsp;&nbsp;

- [00:52:15](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3135) lead time with their boundaries, and estimate,&nbsp; cost of delay, reversibility, opportunity cost,&nbsp;&nbsp;

- [00:52:21](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3141) completion policy and blameless review. On the&nbsp; right are the 5 sources: the Software Engineering&nbsp;&nbsp;

- [00:52:28](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3148) Body of Knowledge, the Computer Science&nbsp; Curricula 2023, the Agile Manifesto principles,&nbsp;&nbsp;

- [00:52:34](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3154) the Scrum Guide and the Kanban Guide. So that is&nbsp; lecture 4. Find where work waits before speeding&nbsp;&nbsp;

- [00:52:41](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3161) anything up. Show working slices early, and keep&nbsp; them fitting together. Say where each clock starts&nbsp;&nbsp;

- [00:52:47](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3167) and stops. Let estimates carry their assumptions,&nbsp; learn what could make later work wasteful, and&nbsp;&nbsp;

- [00:52:55](https://www.youtube.com/watch?v=SQ6TDGisaC0&t=3175) test every process change like a hypothesis. Thank&nbsp; you for watching, and I will see you in week 5.
