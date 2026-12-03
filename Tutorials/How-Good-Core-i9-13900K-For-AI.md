# video tutorial will be added once it is published

[![image](https://img.shields.io/discord/772774097734074388?label=Discord&logo=discord)](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) [![Hits](https://hits.sh/github.com/FurkanGozukara/Stable-Diffusion/blob/main/Tutorials/How-Good-Core-i9-13900K-For-AI.md.svg?style=plastic&label=Hits%20Since%2025.08.27&labelColor=007ec6&logo=SECourses)](https://hits.sh/github.com/FurkanGozukara/Stable-Diffusion/blob/main/Tutorials/How-Good-Core-i9-13900K-For-AI.md) 

[![Patreon](https://img.shields.io/badge/Patreon-Support%20Me-F2EB0E?style=for-the-badge&logo=patreon)](https://www.patreon.com/c/SECourses) [![BuyMeACoffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/DrFurkan) [![Furkan Gözükara Medium](https://img.shields.io/badge/Medium-Follow%20Me-800080?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@furkangozukara) [![Codio](https://img.shields.io/static/v1?style=for-the-badge&message=Articles&color=4574E0&logo=Codio&logoColor=FFFFFF&label=CivitAI)](https://civitai.com/user/SECourses/articles) [![Furkan Gözükara Medium](https://img.shields.io/badge/DeviantArt-Follow%20Me-990000?style=for-the-badge&logo=deviantart&logoColor=white)](https://www.deviantart.com/monstermmorpg)

[![YouTube Channel](https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&logo=youtube)](https://www.youtube.com/SECourses)  [![Furkan Gözükara LinkedIn](https://img.shields.io/badge/LinkedIn-Follow%20Me-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/furkangozukara/)   [![Udemy](https://img.shields.io/static/v1?style=for-the-badge&message=ComfyUI%20%26%20FLUX%20Course&color=A435F0&logo=Udemy&logoColor=FFFFFF&label=Udemy)](https://www.udemy.com/course/comfyui-complete-course-ai-image-generation-editing/?referralCode=A5E3ABF2CE7B485DA84E) [![Udemy](https://img.shields.io/static/v1?style=for-the-badge&message=AI%20Video%20%26%20Image%20Course&color=A435F0&logo=Udemy&logoColor=FFFFFF&label=Udemy)](https://www.udemy.com/course/generative-ai-image-video-audio-swarmui/?referralCode=5CD89FCFD44030920A8F) [![Udemy](https://img.shields.io/static/v1?style=for-the-badge&message=AI%20Upscaling%20Course&color=A435F0&logo=Udemy&logoColor=FFFFFF&label=Udemy)](https://www.udemy.com/course/ai-video-upscaling-upscale-videos-photos-4k/?referralCode=E3A1D9E8D599D577605F) [![Udemy](https://img.shields.io/static/v1?style=for-the-badge&message=LoRA%20Training%20Course&color=A435F0&logo=Udemy&logoColor=FFFFFF&label=Udemy)](https://www.udemy.com/course/lora-training-ai-model-fine-tuning-train-your-own-ai/?referralCode=9147E67185C11E16ABE4) [![Website](https://img.shields.io/badge/Website-furkangozukara.com-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white)](https://furkangozukara.com/) [![Twitter Follow Furkan Gözükara](https://img.shields.io/badge/Twitter-Follow%20Me-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white)](https://x.com/FurkanGozukara)



# How Good Core i9 13900K For AI, Machine Learning, Stable Diffusion, Video Rendering Tasks

# Results shared on Patreon : https://www.patreon.com/posts/84640971

## Core i9 13900K VS Core i7 10700F Benchmarking Results

### Tested Applications

* Stable Diffusion via Automatic1111 Web UI : https://www.youtube.com/playlist?list=PL_pbwdIyffsmclLl0O144nQRnezKlNdx3 
* * (commit id ce38ee8f26d0b84888c72b58cdd9682ac3fd6151 ) (xformers 0.0.20)
* Open AI Whisper : https://www.youtube.com/watch?v=msj3wuYf3d8
* Auto Editor to remove non-speech parts : https://github.com/WyattBlue/auto-editor
* Davinci Resolve (free edition) 4K Video Rendering : https://youtu.be/_-yYRGKyz8E
* Davinci Resolve (free edition) Proxy Media generation 

### Test video for auto-encode and Davinci Resolve

* Duration 00:07:33
* Video: HVC1 3840x2160 60fps 113096kbps [V: hevc main L5.1, yuv420p, 3840x2160, 113096 kb/s]
* Audio: AAC 48000Hz stereo 181kbps [A: SoundHandler (aac lc, 48000 Hz, stereo, 181 kb/s)]

### Whisper Used Command

GPU test :

```whisper "C:\13900k cpu review\test.mp3" --model large-v1 --language en --initial_prompt "Welcome our Youtube channel." --best_of 10 --beam_size 10```

CPU test :

```whisper "C:\13900k cpu review\test.mp3" --model large-v1 --language en --initial_prompt "Welcome our Youtube channel." --device cpu --best_of 10 --beam_size 10```
 

### Auto Editor Used Command

https://github.com/WyattBlue/auto-editor

```auto-editor "C:\13900k cpu review\test.mp4" --no-open --edit audio:threshold=0.04 --video-bitrate 30000000 --show-ffmpeg-commands```
 
### GPU-z Validation

 * GPU : RTX 3090

GPU-z Validation Link : **https://www.techpowerup.com/gpuz/details/m696w**
 
### CPU-z 10700F
 
 * CPU : 10700F (@4588.78 MHz)
 * RAM : Kingston 16384 MB (DDR4-2400) (@2660 MHZ)
 
CPU-z Validation Link : **https://valid.x86.fr/asaijw**

### CPU-z 13900K
 
 * CPU : 13900K (@5600 MHz)
 * RAM : Kingston 16384 MB (DDR4-2400) (@3000 MHz)
 
CPU-z Validation Link : **https://valid.x86.fr/7i8azi**
 



 
