# ComfyUI Biggest Frontend Update Since June, Subgraph, New Manager UI, Mini Map and More

## Full tutorial link > https://www.youtube.com/watch?v=Dnk_Vsd95Nc
## Written guide, chapter notes and full transcript > https://furkangozukara.com/videos/tame-messy-comfyui-workflows-with-subgraphs-the-0-3-51-frontend/

[![ComfyUI Biggest Frontend Update Since June, Subgraph, New Manager UI, Mini Map and More](https://img.youtube.com/vi/Dnk_Vsd95Nc/sddefault.jpg)](https://www.youtube.com/watch?v=Dnk_Vsd95Nc "ComfyUI Biggest Frontend Update Since June, Subgraph, New Manager UI, Mini Map and More")

<table><tr><td><b>🌐&nbsp;Website</b></td><td><a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/furkangozukara.com-Apps%2C%20Tutorials%20%26%20Courses-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="furkangozukara.com"></a></td></tr><tr><td><b>📺&nbsp;Watch&nbsp;&amp;&nbsp;join</b></td><td><a href="https://www.youtube.com/@SECourses"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&logo=youtube&logoColor=white" alt="SECourses on YouTube"></a> <a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-SECourses-F96854?style=for-the-badge&logo=patreon&logoColor=white" alt="SECourses on Patreon"></a> <a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/discord/772774097734074388?style=for-the-badge&label=Discord&logo=discord&logoColor=white&color=5865F2" alt="SECourses Discord"></a></td></tr><tr><td><b>🎓&nbsp;Udemy&nbsp;courses</b></td><td><a href="https://www.udemy.com/course/comfyui-complete-course-ai-image-generation-editing/?referralCode=A5E3ABF2CE7B485DA84E"><img src="https://img.shields.io/badge/Udemy-ComfyUI%20%26%20FLUX-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: ComfyUI & FLUX"></a> <a href="https://www.udemy.com/course/generative-ai-image-video-audio-swarmui/?referralCode=5CD89FCFD44030920A8F"><img src="https://img.shields.io/badge/Udemy-AI%20Video%20%26%20Image-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: AI Video & Image"></a> <a href="https://www.udemy.com/course/ai-video-upscaling-upscale-videos-photos-4k/?referralCode=E3A1D9E8D599D577605F"><img src="https://img.shields.io/badge/Udemy-AI%20Upscaling-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: AI Upscaling"></a> <a href="https://www.udemy.com/course/lora-training-ai-model-fine-tuning-train-your-own-ai/?referralCode=9147E67185C11E16ABE4"><img src="https://img.shields.io/badge/Udemy-LoRA%20Training-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: LoRA Training"></a></td></tr><tr><td><b>🔗&nbsp;Follow</b></td><td><a href="https://www.linkedin.com/in/furkangozukara/"><img src="https://img.shields.io/badge/LinkedIn-Furkan%20G%C3%B6z%C3%BCkara-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Furkan Gözükara on LinkedIn"></a> <a href="https://x.com/FurkanGozukara"><img src="https://img.shields.io/badge/X-@FurkanGozukara-000000?style=for-the-badge&logo=x&logoColor=white" alt="Furkan Gözükara on X"></a> <a href="https://medium.com/@furkangozukara"><img src="https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white" alt="Furkan Gözükara on Medium"></a> <a href="https://civitai.com/user/SECourses/articles"><img src="https://img.shields.io/badge/CivitAI-Articles-1971C2?style=for-the-badge&logo=civitai&logoColor=white" alt="SECourses on CivitAI"></a> <a href="https://www.deviantart.com/monstermmorpg"><img src="https://img.shields.io/badge/DeviantArt-Gallery-05CC47?style=for-the-badge&logo=deviantart&logoColor=white" alt="DeviantArt gallery"></a></td></tr><tr><td><b>☕&nbsp;Support</b></td><td><a href="https://www.buymeacoffee.com/DrFurkan"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-DrFurkan-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee"></a> <a href="https://hits.sh/github.com/FurkanGozukara/Stable-Diffusion/blob/main/Tutorials/ComfyUI-Biggest-Frontend-Update-Since-June-Subgraph-New-Manager-UI-Mini-Map-and-More.md"><img src="https://hits.sh/github.com/FurkanGozukara/Stable-Diffusion/blob/main/Tutorials/ComfyUI-Biggest-Frontend-Update-Since-June-Subgraph-New-Manager-UI-Mini-Map-and-More.md.svg?style=for-the-badge&label=Views&color=0EA5E9&labelColor=1F2937" alt="Page views"></a></td></tr></table>


ComfyUI 0.3.51 changes and amazing new features and improvements full tutorial and guide. Official source : [https://blog.comfy.org/p/comfyui-035-frontend-updates](https://blog.comfy.org/p/comfyui-035-frontend-updates)

Update Logs

Hello community! With the release of ComfyUI 0.3.51, you may have noticed some major frontend changes. This is our biggest frontend update since June!

Subgraph

Subgraph is officially available in stable releases, and it now supports unpacking a subgraph back into its original nodes on the main graph.

Subgraph is:

A package of selected nodes with complete Input/Output

Looks and functions like one single "super-node"

Feels like a folder - you can dive inside and edit

A reusable module of your workflow, easy to copy and paste

And the subgraph feature is still evolving. Upcoming improvements include:

Publishing subgraphs as reusable nodes

Synchronizing updates across linked subgraph instances

Automatically generating subgraph widgets

New Manager UI

Manager is your hub for installing and managing custom nodes.

You can now access the redesigned UI by clicking “Manager Extension” in the top bar.

Mini Map

Easier canvas navigation by moving around with the Mini Map.

Standard Navigation Mode

We’ve added a new standard navigation mode to the frontend:

Use the mouse wheel to scroll across the canvas

Switch back to the legacy zoom mode anytime in the settings

Tab Preview

Tabs now support previews, so you can check them without switching.

Shortcut Panel

See all shortcuts in the shortcut panel. Any changes you make are updated in real time.

Help Center

Stay informed of the release information by checking changelogs directly in the Help Center.

We know there are still areas to improve, and we’ve received tons of valuable feedback from the community.

We’ll continue refining the experience in upcoming versions.

As always, enjoy creating with ComfyUI!



### Video Transcription


- [00:00:37](https://www.youtube.com/watch?v=Dnk_Vsd95Nc&t=37) [Music] Heat

- [00:00:55](https://www.youtube.com/watch?v=Dnk_Vsd95Nc&t=55) here. Heat.

- [00:00:57](https://www.youtube.com/watch?v=Dnk_Vsd95Nc&t=57) Heat. [Music]
