<table><tr><td><b>🌐&nbsp;Website</b></td><td><a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/furkangozukara.com-Apps%2C%20Tutorials%20%26%20Courses-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="furkangozukara.com"></a></td></tr><tr><td><b>📺&nbsp;Watch&nbsp;&amp;&nbsp;join</b></td><td><a href="https://www.youtube.com/@SECourses"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&logo=youtube&logoColor=white" alt="SECourses on YouTube"></a> <a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-SECourses-F96854?style=for-the-badge&logo=patreon&logoColor=white" alt="SECourses on Patreon"></a> <a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/discord/772774097734074388?style=for-the-badge&label=Discord&logo=discord&logoColor=white&color=5865F2" alt="SECourses Discord"></a></td></tr><tr><td><b>🎓&nbsp;Udemy&nbsp;courses</b></td><td><a href="https://www.udemy.com/course/comfyui-complete-course-ai-image-generation-editing/?referralCode=A5E3ABF2CE7B485DA84E"><img src="https://img.shields.io/badge/Udemy-ComfyUI%20%26%20FLUX-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: ComfyUI & FLUX"></a> <a href="https://www.udemy.com/course/generative-ai-image-video-audio-swarmui/?referralCode=5CD89FCFD44030920A8F"><img src="https://img.shields.io/badge/Udemy-AI%20Video%20%26%20Image-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: AI Video & Image"></a> <a href="https://www.udemy.com/course/ai-video-upscaling-upscale-videos-photos-4k/?referralCode=E3A1D9E8D599D577605F"><img src="https://img.shields.io/badge/Udemy-AI%20Upscaling-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: AI Upscaling"></a> <a href="https://www.udemy.com/course/lora-training-ai-model-fine-tuning-train-your-own-ai/?referralCode=9147E67185C11E16ABE4"><img src="https://img.shields.io/badge/Udemy-LoRA%20Training-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: LoRA Training"></a></td></tr><tr><td><b>🔗&nbsp;Follow</b></td><td><a href="https://www.linkedin.com/in/furkangozukara/"><img src="https://img.shields.io/badge/LinkedIn-Furkan%20G%C3%B6z%C3%BCkara-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Furkan Gözükara on LinkedIn"></a> <a href="https://x.com/FurkanGozukara"><img src="https://img.shields.io/badge/X-@FurkanGozukara-000000?style=for-the-badge&logo=x&logoColor=white" alt="Furkan Gözükara on X"></a> <a href="https://medium.com/@furkangozukara"><img src="https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white" alt="Furkan Gözükara on Medium"></a> <a href="https://civitai.com/user/SECourses/articles"><img src="https://img.shields.io/badge/CivitAI-Articles-1971C2?style=for-the-badge&logo=civitai&logoColor=white" alt="SECourses on CivitAI"></a> <a href="https://www.deviantart.com/monstermmorpg"><img src="https://img.shields.io/badge/DeviantArt-Gallery-05CC47?style=for-the-badge&logo=deviantart&logoColor=white" alt="DeviantArt gallery"></a></td></tr><tr><td><b>☕&nbsp;Support</b></td><td><a href="https://www.buymeacoffee.com/DrFurkan"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-DrFurkan-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee"></a> <a href="https://hits.sh/github.com/FurkanGozukara/Stable-Diffusion/blob/main/Tutorials/How-To-Use-Automatic1111-On-RunPod-With-SDXL.md"><img src="https://hits.sh/github.com/FurkanGozukara/Stable-Diffusion/blob/main/Tutorials/How-To-Use-Automatic1111-On-RunPod-With-SDXL.md.svg?style=for-the-badge&label=Views&color=0EA5E9&labelColor=1F2937" alt="Page views"></a></td></tr></table>

# [Tutorial] How To Use Automatic1111 SD Web UI With SDXL On RunPod Full Tutorial / Guide
## Tutorial Video link > [How to use Stable Diffusion X-Large (SDXL) with Automatic1111 Web UI on RunPod - Easy Tutorial](https://youtu.be/mDW4zqh8R40)

## *The batch size image generation speed shown in the video is incorrect. I mistakenly chosen Batch count instead of Batch size.*

## Register or Login Runpod : https://bit.ly/RunPodIO

* How to use RunPod master tutorial including runpodctl
* [Ultimate RunPod Tutorial For Stable Diffusion - Automatic1111 - Data Transfers, Extensions, CivitAI](https://youtu.be/QN1vdGhjcRc)

* Automatic1111 Github Repo : https://github.com/AUTOMATIC1111/stable-diffusion-webui
* RunPod template name : RunPod Stable Diffusion (stable-diffusion:web-ui-9.1.0 or newer)

## Initial Instruction for Both Automatic and Manual Installation

**IMPORTANT - First modify relauncher.py as shown in [video](https://youtu.be/mDW4zqh8R40) and restart the pod (only 1 time necessary)**

```
while (n<1):
```

## 1 Click Installer For RunPod

* Download 1_click_auto1111_SDXL.sh from here: https://www.patreon.com/posts/1-click-runpod-86438018
* Upload 1_click_auto1111_SDXL.sh into workspace folder
* Execute below command and wait until all is done
* It will install latest Automatic1111 that supports SDXL and will download SDXL model files automatically

```
chmod +x 1_click_auto1111_SDXL.sh
./1_click_auto1111_SDXL.sh
```

**For running it after install run below command and use 3001 connect button on MyPods interface**
* If it doesn't start at the first time execute again

```
fuser -k 3000/tcp
cd /workspace/stable-diffusion-webui
python relauncher.py
```


## PC Automatic1111 SDXL Installation

* [How To Use SDXL in Automatic1111 Web UI - SD Web UI vs ComfyUI - Easy Local Install Tutorial / Guide](https://youtu.be/eY_v5IR4dUQ)


### Manual Step by Step Install

* Execute below commands 1 by 1
* Move into /workspace/stable-diffusion-webui
* Download or save somewhere webui-user.sh
* Move into /workspace/stable-diffusion-webui and start a new terminal
* 

```
git stash
```

```
git checkout master
```

```
git pull
```

* We skip checkout dev since not necessary anymore

* Upload back webui-user.sh
* Remove --skip-install

### How To Download SDXL Models
* SDXL 1.0 is released. Links are updated. Just execute below command inside models > Stable Diffusion folder
* No need Hugging Face account anymore
* I have upated auto installer as well

```
wget https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/resolve/main/sd_xl_base_1.0.safetensors
```

```
wget https://huggingface.co/stabilityai/stable-diffusion-xl-refiner-1.0/resolve/main/sd_xl_refiner_1.0.safetensors
```

### How To Run After Install

* Run below command and then use port 3001 connect button on MyPods section of the RunPod.io website
* If it doesn't start at the first time execute again
```
fuser -k 3000/tcp
cd /workspace/stable-diffusion-webui
python relauncher.py
```


