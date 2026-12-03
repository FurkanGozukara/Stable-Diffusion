# How I made ChatGPT to write a working method in .NET C# to disable enabled ethernet cards

## Full tutorial link > https://www.youtube.com/watch?v=Bq9KUc4NnwE
## Written guide, chapter notes and full transcript > https://furkangozukara.com/videos/chatgpt-s-c-code-didn-t-work-so-i-told-it-the-errors-until-it-fixed/

[![How I made ChatGPT to write a working method in .NET C# to disable enabled ethernet cards](https://img.youtube.com/vi/Bq9KUc4NnwE/sddefault.jpg)](https://www.youtube.com/watch?v=Bq9KUc4NnwE "How I made ChatGPT to write a working method in .NET C# to disable enabled ethernet cards")

<table><tr><td><b>🌐&nbsp;Website</b></td><td><a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/furkangozukara.com-Apps%2C%20Tutorials%20%26%20Courses-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="furkangozukara.com"></a></td></tr><tr><td><b>📺&nbsp;Watch&nbsp;&amp;&nbsp;join</b></td><td><a href="https://www.youtube.com/@SECourses"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&logo=youtube&logoColor=white" alt="SECourses on YouTube"></a> <a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-SECourses-F96854?style=for-the-badge&logo=patreon&logoColor=white" alt="SECourses on Patreon"></a> <a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/discord/772774097734074388?style=for-the-badge&label=Discord&logo=discord&logoColor=white&color=5865F2" alt="SECourses Discord"></a></td></tr><tr><td><b>🎓&nbsp;Udemy&nbsp;courses</b></td><td><a href="https://www.udemy.com/course/comfyui-complete-course-ai-image-generation-editing/?referralCode=A5E3ABF2CE7B485DA84E"><img src="https://img.shields.io/badge/Udemy-ComfyUI%20%26%20FLUX-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: ComfyUI & FLUX"></a> <a href="https://www.udemy.com/course/generative-ai-image-video-audio-swarmui/?referralCode=5CD89FCFD44030920A8F"><img src="https://img.shields.io/badge/Udemy-AI%20Video%20%26%20Image-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: AI Video & Image"></a> <a href="https://www.udemy.com/course/ai-video-upscaling-upscale-videos-photos-4k/?referralCode=E3A1D9E8D599D577605F"><img src="https://img.shields.io/badge/Udemy-AI%20Upscaling-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: AI Upscaling"></a> <a href="https://www.udemy.com/course/lora-training-ai-model-fine-tuning-train-your-own-ai/?referralCode=9147E67185C11E16ABE4"><img src="https://img.shields.io/badge/Udemy-LoRA%20Training-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: LoRA Training"></a></td></tr><tr><td><b>🔗&nbsp;Follow</b></td><td><a href="https://www.linkedin.com/in/furkangozukara/"><img src="https://img.shields.io/badge/LinkedIn-Furkan%20G%C3%B6z%C3%BCkara-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Furkan Gözükara on LinkedIn"></a> <a href="https://x.com/FurkanGozukara"><img src="https://img.shields.io/badge/X-@FurkanGozukara-000000?style=for-the-badge&logo=x&logoColor=white" alt="Furkan Gözükara on X"></a> <a href="https://medium.com/@furkangozukara"><img src="https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white" alt="Furkan Gözükara on Medium"></a> <a href="https://civitai.com/user/SECourses/articles"><img src="https://img.shields.io/badge/CivitAI-Articles-1971C2?style=for-the-badge&logo=civitai&logoColor=white" alt="SECourses on CivitAI"></a> <a href="https://www.deviantart.com/monstermmorpg"><img src="https://img.shields.io/badge/DeviantArt-Gallery-05CC47?style=for-the-badge&logo=deviantart&logoColor=white" alt="DeviantArt gallery"></a></td></tr><tr><td><b>☕&nbsp;Support</b></td><td><a href="https://www.buymeacoffee.com/DrFurkan"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-DrFurkan-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee"></a> <a href="https://hits.sh/github.com/FurkanGozukara/Stable-Diffusion/blob/main/Tutorials/How-I-made-ChatGPT-to-write-a-working-method-in-NET-C-to-disable-enabled-ethernet-cards.md"><img src="https://hits.sh/github.com/FurkanGozukara/Stable-Diffusion/blob/main/Tutorials/How-I-made-ChatGPT-to-write-a-working-method-in-NET-C-to-disable-enabled-ethernet-cards.md.svg?style=for-the-badge&label=Views&color=0EA5E9&labelColor=1F2937" alt="Page views"></a></td></tr></table>


This was a request from one of my students. It took me few try to get it work.

#dotnet #csharp #chatgpt

thumbnail: freepik - macrovector



### Video Transcription


- [00:00:00](https://www.youtube.com/watch?v=Bq9KUc4NnwE&t=0) One of my students asked me to how he can&nbsp; disable his ethernet card with C# code.

- [00:00:05](https://www.youtube.com/watch?v=Bq9KUc4NnwE&t=5) So I have asked it to ChatGPT as you can see&nbsp; here. It has provided me an answer but it wasn't&nbsp;&nbsp;

- [00:00:12](https://www.youtube.com/watch?v=Bq9KUc4NnwE&t=12) working. So I said that and ni doesn't have&nbsp; disable method. So it generated another

- [00:00:19](https://www.youtube.com/watch?v=Bq9KUc4NnwE&t=19) answer for me as can be seen here and then&nbsp; I have said that what is the using for&nbsp;&nbsp;

- [00:00:26](https://www.youtube.com/watch?v=Bq9KUc4NnwE&t=26) INetworkLinkLayerInfo? It was missing in the&nbsp; references. Then it has given me an answer but it&nbsp;&nbsp;

- [00:00:34](https://www.youtube.com/watch?v=Bq9KUc4NnwE&t=34) was still missing in System.Net.NetworkInformation. So I asked again and finally the ChatGPT has&nbsp;&nbsp;

- [00:00:42](https://www.youtube.com/watch?v=Bq9KUc4NnwE&t=42) fixed its all errors and provided the correct&nbsp; answer as can be seen here. This is how you can&nbsp;&nbsp;

- [00:00:50](https://www.youtube.com/watch?v=Bq9KUc4NnwE&t=50) utilize ChatGPT to improve the output of the&nbsp; code that it provides. Thank you for watching.
