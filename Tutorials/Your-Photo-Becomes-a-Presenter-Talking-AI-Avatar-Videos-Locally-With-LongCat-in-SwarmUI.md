# Your Photo Becomes a Presenter: Talking AI Avatar Videos Locally With LongCat in SwarmUI

## Full tutorial link > https://www.youtube.com/watch?v=6LkyNG0Xq9A

## Written guide, chapter notes and full transcript > https://furkangozukara.com/videos/turn-your-photo-and-voice-into-a-talking-video-on-your-own-gpu-with/


[![Your Photo Becomes a Presenter: Talking AI Avatar Videos Locally With LongCat in SwarmUI](https://i.ytimg.com/vi_webp/6LkyNG0Xq9A/maxresdefault.webp)](https://www.youtube.com/watch?v=6LkyNG0Xq9A "Your Photo Becomes a Presenter: Talking AI Avatar Videos Locally With LongCat in SwarmUI")

<table><tr><td><b>🌐&nbsp;Website</b></td><td><a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/furkangozukara.com-Apps%2C%20Tutorials%20%26%20Courses-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="furkangozukara.com"></a></td></tr><tr><td><b>📺&nbsp;Watch&nbsp;&amp;&nbsp;join</b></td><td><a href="https://www.youtube.com/@SECourses"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&logo=youtube&logoColor=white" alt="SECourses on YouTube"></a> <a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-SECourses-F96854?style=for-the-badge&logo=patreon&logoColor=white" alt="SECourses on Patreon"></a> <a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/discord/772774097734074388?style=for-the-badge&label=Discord&logo=discord&logoColor=white&color=5865F2" alt="SECourses Discord"></a></td></tr><tr><td><b>🎓&nbsp;Udemy&nbsp;courses</b></td><td><a href="https://www.udemy.com/course/comfyui-complete-course-ai-image-generation-editing/?referralCode=A5E3ABF2CE7B485DA84E"><img src="https://img.shields.io/badge/Udemy-ComfyUI%20%26%20FLUX-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: ComfyUI & FLUX"></a> <a href="https://www.udemy.com/course/generative-ai-image-video-audio-swarmui/?referralCode=5CD89FCFD44030920A8F"><img src="https://img.shields.io/badge/Udemy-AI%20Video%20%26%20Image-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: AI Video & Image"></a> <a href="https://www.udemy.com/course/ai-video-upscaling-upscale-videos-photos-4k/?referralCode=E3A1D9E8D599D577605F"><img src="https://img.shields.io/badge/Udemy-AI%20Upscaling-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: AI Upscaling"></a> <a href="https://www.udemy.com/course/lora-training-ai-model-fine-tuning-train-your-own-ai/?referralCode=9147E67185C11E16ABE4"><img src="https://img.shields.io/badge/Udemy-LoRA%20Training-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: LoRA Training"></a></td></tr><tr><td><b>🔗&nbsp;Follow</b></td><td><a href="https://www.linkedin.com/in/furkangozukara/"><img src="https://img.shields.io/badge/LinkedIn-Furkan%20G%C3%B6z%C3%BCkara-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Furkan Gözükara on LinkedIn"></a> <a href="https://x.com/FurkanGozukara"><img src="https://img.shields.io/badge/X-@FurkanGozukara-000000?style=for-the-badge&logo=x&logoColor=white" alt="Furkan Gözükara on X"></a> <a href="https://medium.com/@furkangozukara"><img src="https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white" alt="Furkan Gözükara on Medium"></a> <a href="https://civitai.com/user/SECourses/articles"><img src="https://img.shields.io/badge/CivitAI-Articles-1971C2?style=for-the-badge&logo=civitai&logoColor=white" alt="SECourses on CivitAI"></a> <a href="https://www.deviantart.com/monstermmorpg"><img src="https://img.shields.io/badge/DeviantArt-Gallery-05CC47?style=for-the-badge&logo=deviantart&logoColor=white" alt="DeviantArt gallery"></a></td></tr><tr><td><b>☕&nbsp;Support</b></td><td><a href="https://www.buymeacoffee.com/DrFurkan"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-DrFurkan-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee"></a> <a href="https://hits.sh/github.com/FurkanGozukara/Stable-Diffusion/blob/main/Tutorials/Your-Photo-Becomes-a-Presenter-Talking-AI-Avatar-Videos-Locally-With-LongCat-in-SwarmUI.md"><img src="https://hits.sh/github.com/FurkanGozukara/Stable-Diffusion/blob/main/Tutorials/Your-Photo-Becomes-a-Presenter-Talking-AI-Avatar-Videos-Locally-With-LongCat-in-SwarmUI.md.svg?style=for-the-badge&label=Views&color=0EA5E9&labelColor=1F2937" alt="Page views"></a></td></tr></table>


Our new LongCat Avatar 1.6 "3 Steps Really Fast" preset turns one photo and one audio file into a lip-synced talking video 2.9 times faster than the default 8 steps, with nearly the same picture: 4 min 24 s instead of 12 min 35 s for the same 15-second 720p clip on one RTX 5090 (conditions below). We built this 3-step pipeline ourselves; it ships for ComfyUI (our installer, V154) and SwarmUI (presets pack v92), and one click in our SwarmUI Model Downloader (v195) gets every model. You also see MiniMax H3 break on 30 seconds of audio while LongCat keeps going, up to a two-minute lesson made in one run.

Written guide, chapter notes and full transcript: [https://furkangozukara.com/videos/turn-your-photo-and-voice-into-a-talking-video-on-your-own-gpu-with/](https://furkangozukara.com/videos/turn-your-photo-and-voice-into-a-talking-video-on-your-own-gpu-with/)

Links:

Download: ComfyUI installer zip (V154) with the preset (our ComfyUI post): [ [https://www.patreon.com/posts/105023709](https://www.patreon.com/posts/105023709) ]

SwarmUI version: presets pack v92 and Model Downloader v195 (our SwarmUI post): [ [https://www.patreon.com/posts/114517862](https://www.patreon.com/posts/114517862) ]

SECourses Premium Upscaler app (RelayVSR): [ [https://www.patreon.com/posts/secourses-pro-150202809](https://www.patreon.com/posts/secourses-pro-150202809) ]

AI Avatar Model Showdown (MiniMax H3, LongCat and more): [ [https://youtu.be/aOM_YEiskLg](https://youtu.be/aOM_YEiskLg) ]

ComfyUI installation tutorial: [ [https://youtu.be/nxsCBTcCVp4](https://youtu.be/nxsCBTcCVp4) ]

SwarmUI full tutorial: [ [https://youtu.be/0HmIeeI1iBo](https://youtu.be/0HmIeeI1iBo) ]

SECourses Discord: [ [https://discord.com/invite/software-engineering-courses-secourses-772774097734074388](https://discord.com/invite/software-engineering-courses-secourses-772774097734074388) ]

You will learn how to open the preset in ComfyUI with Ctrl+O, upload the soundtrack (the video is as long as the audio) and the photo, keep the default scene prompt or type one short line, see what makes it fast, choose 720p, 480p or a custom size and press Run. In SwarmUI you filter the presets for really fast, reset the parameters, Direct Apply the preset, attach the chef's audio and photo and press Generate. Finally you download the LongCat Avatar core bundle (11 models, almost 40 GB) with one click.

Use the chapters to jump to install steps, setup, generation settings and advanced features.

Chapters:

[00:00:00](https://youtu.be/6LkyNG0Xq9A?t=0) Talking video from one photo, 2.9x faster than 8 steps

[00:00:25](https://youtu.be/6LkyNG0Xq9A?t=25) Default 8 steps vs our 3 steps on one clip

[00:00:40](https://youtu.be/6LkyNG0Xq9A?t=40) A two-minute math lesson made in one run

[00:00:51](https://youtu.be/6LkyNG0Xq9A?t=51) LongCat Avatar 1.6 Really Fast preset for ComfyUI and SwarmUI

[00:01:03](https://youtu.be/6LkyNG0Xq9A?t=63) The 3-step pipeline we built ourselves

[00:01:29](https://youtu.be/6LkyNG0Xq9A?t=89) RTX 5090 speed test: 3, 4 and 8 steps

[00:01:54](https://youtu.be/6LkyNG0Xq9A?t=114) Face close-up: lip sync and detail across step counts

[00:02:06](https://youtu.be/6LkyNG0Xq9A?t=126) Our MiniMax H3 lip sync preset at 832 x 1248

[00:02:22](https://youtu.be/6LkyNG0Xq9A?t=142) 30 seconds of audio: MiniMax H3 vs LongCat 3 steps

[00:02:48](https://youtu.be/6LkyNG0Xq9A?t=168) One-minute and two-minute talking videos in a single run

[00:03:17](https://youtu.be/6LkyNG0Xq9A?t=197) Why any length works: segments that continue each other

[00:03:29](https://youtu.be/6LkyNG0Xq9A?t=209) ComfyUI: open the 3 Steps Really Fast preset with Ctrl+O

[00:04:01](https://youtu.be/6LkyNG0Xq9A?t=241) Upload the audio and photo, add a scene prompt

[00:04:47](https://youtu.be/6LkyNG0Xq9A?t=287) What makes it fast: 3 steps and INT8 attention

[00:05:00](https://youtu.be/6LkyNG0Xq9A?t=300) Size modes: 480p, 720p or a custom size

[00:05:41](https://youtu.be/6LkyNG0Xq9A?t=341) Press Run and watch the finished barista video

[00:06:08](https://youtu.be/6LkyNG0Xq9A?t=368) SwarmUI: apply the same preset with one click

[00:06:37](https://youtu.be/6LkyNG0Xq9A?t=397) Add the chef's audio and photo, then Generate

[00:07:33](https://youtu.be/6LkyNG0Xq9A?t=453) One-click download: the LongCat Avatar core bundle

[00:07:58](https://youtu.be/6LkyNG0Xq9A?t=478) Get the ComfyUI installer and presets from the post

[00:08:14](https://youtu.be/6LkyNG0Xq9A?t=494) Recap: any length, 2.9 times faster with 3 steps

Music: Captain by Topher Mohr and Alex Elena, Vibe Check by Blue Deer Studio, Tomorrow's Light by Telecasted, Candy Apple Blue by Surf Ninja 3, Ponte de Abril by Steve Adams, In it to Win it by Dan "Lebo" Lebowitz, Tone Seeker, Say Yeah by Topher Mohr and Alex Elena, Night Run Away by An Jone.

Tested November 19, 2026 on one RTX 5090 32 GB (ComfyUI V154 with --reserve-vram 3, presets as shipped, same photo, 15.36 s audio and seed, 800 x 1152, one job at a time): 8 steps 12 min 35 s, 4 steps 6 min 33 s, 3 steps 4 min 24 s with the models loaded (2.9 times faster). Our 3-step times apply that day's LongCat node update at 8.2 percent faster, its smaller measured gain. AI demo clips are shown upscaled 4x with RelayVSR (SECourses Premium Upscaler); times are generation times. SSIM against 8 steps: 0.87 (3 steps), 0.89 (4 steps). 3 steps: 31.5 s of audio in 9 min 23 s, 60 s in 17 min 9 s, 119.6 s in 34 min 24 s. MiniMax H3 Lip Synch Turbo 4 Steps at 832 x 1248: 15 s in 4 min 27 s; the 31.5 s chef audio ran 12 min 20 s and returned grey noise. The barista run in the video took about five minutes with the screen recording running.

Our pipeline: one premerged model with an exact in-place switch between the DMD and OPSD merges (no LoRA work at run time), three of the official eight distilled steps, INT8 attention and a last segment only as long as the audio. 3.7-second segments continue each other with your photo as the identity anchor, and the saved video keeps your audio.

This video is for creators, marketers, teachers and small businesses who want adverts, lessons and presenter clips from a photo and a voice on their own NVIDIA GPU. New to ComfyUI or SwarmUI? Start with the tutorials above. Thank you for watching.



### Video Transcription


- [00:00:10](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=10) This coffee shop advert took under 4.5 minutes on one RTX 5090. One photo, 15 seconds of audio,

- [00:00:19](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=19) and our new 3-step LongCat preset made every frame. The default 8 steps need over twelve and a

- [00:00:28](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=28) half minutes for the very same clip. Ours finishes in under 4.5, 2.9 times faster, and the 2 faces

- [00:00:37](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=37) look nearly identical. And it is not limited to short clips. This is a full 2-minute math lesson,

- [00:00:45](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=45) made in one single run from one photo and one audio file. This is LongCat Avatar 1.6

- [00:00:53](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=53) with our Really Fast preset for ComfyUI and SwarmUI. It turns any photo and any speech

- [00:00:59](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=59) into a lip-synced talking video. We built this pipeline ourselves: a premerged model,

- [00:01:08](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=68) 3 of the 8 distilled steps, faster attention, and a last segment that ends exactly with the

- [00:01:15](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=75) audio. Next I'll compare every option side by side with real timings, show you which model breaks

- [00:01:23](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=83) on longer audio, and then run it step by step in ComfyUI and SwarmUI. Here is the test. Same photo,

- [00:01:31](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=91) same 15-second voice, same seed, all at 720p on one RTX 5090. Only the number of steps changes. 8

- [00:01:42](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=102) steps took 12 minutes and 35 seconds. 4 steps took 6.5 minutes. Our 3-step preset took just 4 minutes

- [00:01:52](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=112) and 24 seconds. Now look closely at the mouth and the eyes. The detail stays, the lip sync stays,

- [00:02:00](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=120) and almost two-thirds of the waiting is simply gone. Next to it, our MiniMax H3 lip sync preset

- [00:02:10](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=130) at its own size of 832 by 1248. 15 seconds took about 4.5 minutes, close to our 3-step LongCat,

- [00:02:20](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=140) and it looks great too. But double the audio to 30 seconds, and look what happens. MiniMax H3

- [00:02:29](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=149) breaks down completely, and the whole video turns into grey noise. LongCat simply keeps

- [00:02:36](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=156) going. 30 seconds, every word in sync, in about 9.5 minutes, because it builds the video in short

- [00:02:44](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=164) segments that continue each other. A full minute? Here is a video for a financial planning firm,

- [00:02:52](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=172) 60 seconds long, made in about 17 minutes on the same graphics card. And 2 full minutes: an online

- [00:03:05](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=185) math lesson, made in about 34 minutes on one RTX 5090. Same face, same classroom, from the first

- [00:03:14](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=194) second to the last. Each segment of 3.7 seconds starts from the end of the previous one, with your

- [00:03:23](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=203) photo as the identity anchor, so length is never a problem. Here is ComfyUI from our own installer.

- [00:03:32](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=212) Press Ctrl+O, and the file picker opens right inside the Presets folder, with our brand new

- [00:03:39](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=219) preset on top: LongCat Avatar 3 Steps Really Fast. Open it, and the whole workflow loads instantly,

- [00:03:47](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=227) ready to go. The start here note explains everything. The soundtrack is the one input

- [00:03:53](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=233) you need. The photo is optional, and so is a short sentence that describes the scene.

- [00:04:01](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=241) Now let's load the inputs. First, the soundtrack. Our example is a 15-second coffee shop advert,

- [00:04:08](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=248) spoken by the default demo voice of our own text-to-speech app. Click choose file to upload,

- [00:04:14](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=254) and simply pick barista.wav from the examples folder. Then the photo. I pick barista.png,

- [00:04:21](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=261) a young barista in his cap and apron. The video keeps his face, and adds the motion and the

- [00:04:28](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=268) speech. Next, the scene prompt. The preset already holds a good default sentence, and you can simply

- [00:04:35](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=275) keep it. Here I type my own short line instead: a barista in a cozy coffee shop. That is all the

- [00:04:42](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=282) model needs to know about the scene. Here is what makes it so fast: 3 distilled steps instead of the

- [00:04:51](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=291) official 8, INT8 attention, and a last segment that is shortened to end exactly with the audio.

- [00:05:00](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=300) 720p is the default size. The list also has 480p, which is faster, and a custom width and height.

- [00:05:08](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=308) I keep 720p. Now press Run. The first run loads the models into memory, so for a little while the

- [00:05:19](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=319) live preview stays empty on the screen, and that is completely normal. Then the segments arrive

- [00:05:27](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=327) one after another, each one 3.7 seconds of video that picks up exactly where the last one ended,

- [00:05:34](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=334) until the whole 15-second advert is done, from start to finish. Here is our barista,

- [00:05:42](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=342) made in about 5 minutes on one RTX 5090, with the screen recording running. Let's watch and listen.

- [00:06:08](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=368) SwarmUI has the very same preset. Open the Presets tab, type really fast in the filter,

- [00:06:14](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=374) and there it is: LongCat Avatar 3 Steps Really Fast, with its thumbnail in view. First,

- [00:06:23](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=383) Quick Tools, Reset Params to Default, so nothing old is left over. Then Direct Apply on the card

- [00:06:31](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=391) sets every value of the preset, and our premerged LongCat model is ready. Now the inputs. Add image,

- [00:06:39](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=399) video or audio attaches our chef's soundtrack, a 30-second restaurant advert. The photo goes

- [00:06:46](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=406) into the Init Image group, so I open that one too. Here is our chef, a bald, bearded man in his white

- [00:06:55](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=415) jacket. Then I replace the default prompt with one short line about the person and the place. A

- [00:07:05](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=425) chef talks in his restaurant kitchen. That is all SwarmUI needs here. Now press Generate, and the

- [00:07:13](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=433) job starts right away on the same 3-step workflow. 30 seconds of talking video from just one photo,

- [00:07:22](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=442) with every word and every pause in sync. Every model comes from our own Model Downloader. In

- [00:07:37](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=457) the bundles tab, open the LongCat Avatar core bundle: 11 models, almost 40 gigabytes. One click

- [00:07:46](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=466) on Download All gets everything both presets need, including our new premerged model, the default,

- [00:07:55](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=475) at about 20 gigabytes. Our ComfyUI installer, with these presets inside its latest zip,

- [00:08:03](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=483) is on our Patreon post. The link to this post, and to the SwarmUI version as well, will be in the

- [00:08:11](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=491) description of the video. One photo, any audio, any length, and 2.9 times faster with our 3-step

- [00:08:21](https://www.youtube.com/watch?v=6LkyNG0Xq9A&t=501) preset. Grab the presets and the downloader, and make your first talking video today.
