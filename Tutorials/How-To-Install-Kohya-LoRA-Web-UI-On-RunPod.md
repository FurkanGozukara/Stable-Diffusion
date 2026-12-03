<table><tr><td><b>🌐&nbsp;Website</b></td><td><a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/furkangozukara.com-Apps%2C%20Tutorials%20%26%20Courses-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="furkangozukara.com"></a></td></tr><tr><td><b>📺&nbsp;Watch&nbsp;&amp;&nbsp;join</b></td><td><a href="https://www.youtube.com/@SECourses"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&logo=youtube&logoColor=white" alt="SECourses on YouTube"></a> <a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-SECourses-F96854?style=for-the-badge&logo=patreon&logoColor=white" alt="SECourses on Patreon"></a> <a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/discord/772774097734074388?style=for-the-badge&label=Discord&logo=discord&logoColor=white&color=5865F2" alt="SECourses Discord"></a></td></tr><tr><td><b>🎓&nbsp;Udemy&nbsp;courses</b></td><td><a href="https://www.udemy.com/course/comfyui-complete-course-ai-image-generation-editing/?referralCode=A5E3ABF2CE7B485DA84E"><img src="https://img.shields.io/badge/Udemy-ComfyUI%20%26%20FLUX-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: ComfyUI & FLUX"></a> <a href="https://www.udemy.com/course/generative-ai-image-video-audio-swarmui/?referralCode=5CD89FCFD44030920A8F"><img src="https://img.shields.io/badge/Udemy-AI%20Video%20%26%20Image-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: AI Video & Image"></a> <a href="https://www.udemy.com/course/ai-video-upscaling-upscale-videos-photos-4k/?referralCode=E3A1D9E8D599D577605F"><img src="https://img.shields.io/badge/Udemy-AI%20Upscaling-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: AI Upscaling"></a> <a href="https://www.udemy.com/course/lora-training-ai-model-fine-tuning-train-your-own-ai/?referralCode=9147E67185C11E16ABE4"><img src="https://img.shields.io/badge/Udemy-LoRA%20Training-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: LoRA Training"></a></td></tr><tr><td><b>🔗&nbsp;Follow</b></td><td><a href="https://www.linkedin.com/in/furkangozukara/"><img src="https://img.shields.io/badge/LinkedIn-Furkan%20G%C3%B6z%C3%BCkara-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Furkan Gözükara on LinkedIn"></a> <a href="https://x.com/FurkanGozukara"><img src="https://img.shields.io/badge/X-@FurkanGozukara-000000?style=for-the-badge&logo=x&logoColor=white" alt="Furkan Gözükara on X"></a> <a href="https://medium.com/@furkangozukara"><img src="https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white" alt="Furkan Gözükara on Medium"></a> <a href="https://civitai.com/user/SECourses/articles"><img src="https://img.shields.io/badge/CivitAI-Articles-1971C2?style=for-the-badge&logo=civitai&logoColor=white" alt="SECourses on CivitAI"></a> <a href="https://www.deviantart.com/monstermmorpg"><img src="https://img.shields.io/badge/DeviantArt-Gallery-05CC47?style=for-the-badge&logo=deviantart&logoColor=white" alt="DeviantArt gallery"></a></td></tr><tr><td><b>☕&nbsp;Support</b></td><td><a href="https://www.buymeacoffee.com/DrFurkan"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-DrFurkan-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee"></a> <a href="https://hits.sh/github.com/FurkanGozukara/Stable-Diffusion/blob/main/Tutorials/How-To-Install-Kohya-LoRA-Web-UI-On-RunPod.md"><img src="https://hits.sh/github.com/FurkanGozukara/Stable-Diffusion/blob/main/Tutorials/How-To-Install-Kohya-LoRA-Web-UI-On-RunPod.md.svg?style=for-the-badge&label=Views&color=0EA5E9&labelColor=1F2937" alt="Page views"></a></td></tr></table>

# Tutorial For How To Install Kohya LoRA- Web UI On RunPod - Updated 11 August 2023

## Tutorial link for this readme file : https://youtu.be/-xEwaQ54DI4
* Tutorial Video Used .json config file
* Download attached txt file and remove txt extension
* * [test1.json.txt](https://github.com/FurkanGozukara/Stable-Diffusion/files/12327860/test1.json.txt)

https://www.runpod.io/

### Auto Installer For RunPod - Updated 11 August 2023
* Scripts : https://www.patreon.com/posts/84898806
* Upload downloadSDXL.sh
* Open a new terminal and execute command below to auto download SDXL model files into /workspace/
```
chmod +x downloadSDXL.sh
./downloadSDXL.sh
```


* Upload kohya_installer.sh
* Open a new terminal and execute commands below for initial install
```
chmod +x kohya_installer.sh
./kohya_installer.sh
```
* Patiently wait until all operations get completed - [Screenshot](https://cdn-uploads.huggingface.co/production/uploads/6345bd89fe134dfd7a0dba40/rT5O74VPhrFlNdjdkX2dv.png)
* Then start with below command. It will give you gradio link wait it
* Use below command everytime you want to use Kohya LoRA
* You may be need to hit enter twice after copy paste

```
apt update 
yes | apt-get install python3.10-tk
fuser -k 7860/tcp
cd /workspace/kohya_ss
source venv/bin/activate
export CUDA_VISIBLE_DEVICES=0
bash gui.sh --share --headless
```

### Use pre-downloaded ckpt or safetensors for training as source model - mandatory - otherwise you will get error
* Example base training model settings ```/workspace/stable-diffusion-webui/models/Stable-diffusion/v1-5-pruned.ckpt```
* Quick destination folder ```/workspace/stable-diffusion-webui/models/Lora```
* [Screenshot of custom model selection](https://cdn-uploads.huggingface.co/production/uploads/6345bd89fe134dfd7a0dba40/YPU7_TfhK9xOIbynF9Jft.png)

## Kohya Tutorials Recent To Old - Watch Them To Learn With Details

SDXL > [**Become A Master Of SDXL Training With Kohya SS LoRAs - Combine Power Of Automatic1111 & SDXL LoRAs**](https://youtu.be/sBFGitIvD2A)

[![image](https://cdn-uploads.huggingface.co/production/uploads/6345bd89fe134dfd7a0dba40/rXbRquLxFaDGaGlkl-SUp.png)](https://youtu.be/sBFGitIvD2A)

SD 1.5 Models > [**Generate Studio Quality Realistic Photos By Kohya LoRA Stable Diffusion Training - Full Tutorial**](https://youtu.be/TpuDOsuKIBo)

[![image](https://cdn-uploads.huggingface.co/production/uploads/6345bd89fe134dfd7a0dba40/QA9woGfjeql37J9JepbrW.png)](https://youtu.be/TpuDOsuKIBo)

## Find Best Images With DeepFace AI Library

[**How To Find Best Stable Diffusion Generated Images By Using DeepFace AI - DreamBooth / LoRA Training**](https://youtu.be/343I11mhnXs)

[![image](https://user-images.githubusercontent.com/19240467/236293388-6254ff84-0866-4bd4-a5d4-2db3c42be3f0.png)](https://youtu.be/343I11mhnXs)

## How To Use RunPod Tutorial

[**Ultimate RunPod Tutorial For Stable Diffusion - Automatic1111 - Data Transfers, Extensions, CivitAI**](https://www.youtube.com/watch?v=QN1vdGhjcRc) 

[![image](https://cdn-uploads.huggingface.co/production/uploads/6345bd89fe134dfd7a0dba40/NLbuo08ixbjt5t3iG5ioG.png)](https://www.youtube.com/watch?v=QN1vdGhjcRc)

## Resources

* 2700 Ground Truth (Real Person Images) Regularazation / Classification Images With Many Different Aspect Ratios
* https://www.patreon.com/posts/4k-2700-real-84053021
* https://www.patreon.com/posts/1k-resolution-0-85976249
* Video tutorial of these images : https://www.youtube.com/watch?v=QTYX0tgA5ho
* 1 Click RunPodCTL installer script > https://www.patreon.com/posts/1-click-bat-file-87505171
* Network Rank (Dimension) Effect : https://x.com/FurkanGozukara/status/1688613661034635264
* 1 Click Automatic1111 Web UI RunPod Updater / Installer : https://www.patreon.com/posts/1-click-runpod-86438018
 
Realistic Vision V5.1 
```
wget https://huggingface.co/SG161222/Realistic_Vision_V5.1_noVAE/resolve/main/Realistic_Vision_V5.1.safetensors
```

SD 1.5 Best VAE
```
wget https://huggingface.co/stabilityai/sd-vae-ft-mse-original/resolve/main/vae-ft-mse-840000-ema-pruned.ckpt
```

SDXL Best VAE
```
wget https://huggingface.co/stabilityai/sdxl-vae/resolve/main/sdxl_vae.safetensors
```

## Optimizer Extra Arguments For SDXL (Adafactor Optimizer)
```
scale_parameter=False relative_step=False warmup_init=False
```

## How To Install Kohya GUI On RunPod

* Select stable-diffusion:web-ui or stable-diffusion:fast-stable-diffusion templates
* Make container disk size at least 15 GB

Kohya SS Gui Repo : https://github.com/bmaltais/kohya_ss

Patiently wait it can take up to 15 minutes total to install.

```
apt update
```

```
apt-get install python3.10-tk
```

```
cd /workspace
```

```
git clone https://github.com/bmaltais/kohya_ss.git
```

```
cd kohya_ss
```

```
python3 -m venv venv
```

```
source venv/bin/activate
```

```
pip install fastapi==0.99.1
```

```
./setup.sh -n
```

## Usage after install

* Start a new terminal
* Copy paste below code
* You may be need to hit enter twice after copy paste

```
apt update
yes | apt-get install python3.10-tk
fuser -k 7860/tcp
cd /workspace/kohya_ss
source venv/bin/activate
pip install fastapi==0.99.1
bash gui.sh --share --headless
```

## How To Kill Automatic1111 Web UI Instance Before Training And Start Web UI Manually

1 Time modify relauncher.py file as below and do a Pod restart
```
while launch_counter < 1:
```

To kill Automatic1111 Web UI instance
```
fuser -k 3000/tcp
```

To start Automatic1111 Web UI instance again
```
cd /workspace/stable-diffusion-webui
python relauncher.py
```

