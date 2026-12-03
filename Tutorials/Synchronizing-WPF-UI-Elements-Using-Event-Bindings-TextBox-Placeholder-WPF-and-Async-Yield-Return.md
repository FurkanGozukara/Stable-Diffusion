# Synchronizing WPF UI Elements Using Event Bindings, TextBox Placeholder WPF, and Async Yield Return

## Full tutorial link > https://www.youtube.com/watch?v=_sQv3WWtsNY
## Written guide, chapter notes and full transcript > https://furkangozukara.com/videos/synchronizing-wpf-ui-elements-using-event-bindings-textbox/

[![Synchronizing WPF UI Elements Using Event Bindings, TextBox Placeholder WPF, and Async Yield Return](https://img.youtube.com/vi/_sQv3WWtsNY/sddefault.jpg)](https://www.youtube.com/watch?v=_sQv3WWtsNY "Synchronizing WPF UI Elements Using Event Bindings, TextBox Placeholder WPF, and Async Yield Return")

<table><tr><td><b>🌐&nbsp;Website</b></td><td><a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/furkangozukara.com-Apps%2C%20Tutorials%20%26%20Courses-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="furkangozukara.com"></a></td></tr><tr><td><b>📺&nbsp;Watch&nbsp;&amp;&nbsp;join</b></td><td><a href="https://www.youtube.com/@SECourses"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&logo=youtube&logoColor=white" alt="SECourses on YouTube"></a> <a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-SECourses-F96854?style=for-the-badge&logo=patreon&logoColor=white" alt="SECourses on Patreon"></a> <a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/discord/772774097734074388?style=for-the-badge&label=Discord&logo=discord&logoColor=white&color=5865F2" alt="SECourses Discord"></a></td></tr><tr><td><b>🎓&nbsp;Udemy&nbsp;courses</b></td><td><a href="https://www.udemy.com/course/comfyui-complete-course-ai-image-generation-editing/?referralCode=A5E3ABF2CE7B485DA84E"><img src="https://img.shields.io/badge/Udemy-ComfyUI%20%26%20FLUX-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: ComfyUI & FLUX"></a> <a href="https://www.udemy.com/course/generative-ai-image-video-audio-swarmui/?referralCode=5CD89FCFD44030920A8F"><img src="https://img.shields.io/badge/Udemy-AI%20Video%20%26%20Image-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: AI Video & Image"></a> <a href="https://www.udemy.com/course/ai-video-upscaling-upscale-videos-photos-4k/?referralCode=E3A1D9E8D599D577605F"><img src="https://img.shields.io/badge/Udemy-AI%20Upscaling-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: AI Upscaling"></a> <a href="https://www.udemy.com/course/lora-training-ai-model-fine-tuning-train-your-own-ai/?referralCode=9147E67185C11E16ABE4"><img src="https://img.shields.io/badge/Udemy-LoRA%20Training-A435F0?style=for-the-badge&logo=udemy&logoColor=white" alt="Udemy course: LoRA Training"></a></td></tr><tr><td><b>🔗&nbsp;Follow</b></td><td><a href="https://www.linkedin.com/in/furkangozukara/"><img src="https://img.shields.io/badge/LinkedIn-Furkan%20G%C3%B6z%C3%BCkara-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Furkan Gözükara on LinkedIn"></a> <a href="https://x.com/FurkanGozukara"><img src="https://img.shields.io/badge/X-@FurkanGozukara-000000?style=for-the-badge&logo=x&logoColor=white" alt="Furkan Gözükara on X"></a> <a href="https://medium.com/@furkangozukara"><img src="https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white" alt="Furkan Gözükara on Medium"></a> <a href="https://civitai.com/user/SECourses/articles"><img src="https://img.shields.io/badge/CivitAI-Articles-1971C2?style=for-the-badge&logo=civitai&logoColor=white" alt="SECourses on CivitAI"></a> <a href="https://www.deviantart.com/monstermmorpg"><img src="https://img.shields.io/badge/DeviantArt-Gallery-05CC47?style=for-the-badge&logo=deviantart&logoColor=white" alt="DeviantArt gallery"></a></td></tr><tr><td><b>☕&nbsp;Support</b></td><td><a href="https://www.buymeacoffee.com/DrFurkan"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-DrFurkan-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee"></a> <a href="https://hits.sh/github.com/FurkanGozukara/Stable-Diffusion/blob/main/Tutorials/Synchronizing-WPF-UI-Elements-Using-Event-Bindings-TextBox-Placeholder-WPF-and-Async-Yield-Return.md"><img src="https://hits.sh/github.com/FurkanGozukara/Stable-Diffusion/blob/main/Tutorials/Synchronizing-WPF-UI-Elements-Using-Event-Bindings-TextBox-Placeholder-WPF-and-Async-Yield-Return.md.svg?style=for-the-badge&label=Views&color=0EA5E9&labelColor=1F2937" alt="Page views"></a></td></tr></table>


Please consider supporting us on Patreon to gain access to more high-quality and frequent new videos: [https://www.patreon.com/SECourses.](https://www.patreon.com/SECourses.)

Our playlist page offers free access to our C# Programming, .NET Core Programming, ASP.NET Core MVC programming, Machine Learning, Software Engineering, Information Security, and technology-related courses and videos: [https://www.youtube.com/@SECourses/playlists](https://www.youtube.com/@SECourses/playlists)

[00:00:00](https://youtu.be/_sQv3WWtsNY?t=0) Introduction to the lecture

[00:00:52](https://youtu.be/_sQv3WWtsNY?t=52) Composing the .NET Core 7 #WPF application

[00:01:12](https://youtu.be/_sQv3WWtsNY?t=72) Starting to design the user interface

[00:01:44](https://youtu.be/_sQv3WWtsNY?t=104) Starting to code the PlaceHolder text feature for TextBoxes

[00:09:05](https://youtu.be/_sQv3WWtsNY?t=545) How to do unboxing with the "as" keyword

[00:09:28](https://youtu.be/_sQv3WWtsNY?t=568) Start the second part of the lecture. Adding a ListBox

[00:10:20](https://youtu.be/_sQv3WWtsNY?t=620) Defining an ObservableCollection and binding to ListBox for automatic synchronization

[00:13:12](https://youtu.be/_sQv3WWtsNY?t=792) Coding a random value generating method with thread-safe Random.Shared property

[00:14:30](https://youtu.be/_sQv3WWtsNY?t=870) How to access UI elements from static methods in sub-threads

[00:16:14](https://youtu.be/_sQv3WWtsNY?t=974) How to display hidden errors by enabling Common Language Runtime Exceptions in Microsoft Visual Studio

[00:16:49](https://youtu.be/_sQv3WWtsNY?t=1009) Handling "the calling thread cannot access this object because a different thread owns it error" for UI elements

[00:17:51](https://youtu.be/_sQv3WWtsNY?t=1071) How to do synchronization with Dispatcher.BeginInvoke

[00:18:44](https://youtu.be/_sQv3WWtsNY?t=1124) Starting the third part of the lecture. #Binding #UI elements to automatically notify properties

[00:19:35](https://youtu.be/_sQv3WWtsNY?t=1175) How to use #ObservableObject and #ObservableProperty of Microsoft Toolkit MVVM and Community Toolkit

[00:23:05](https://youtu.be/_sQv3WWtsNY?t=1385) How to bind UI element to ObservableProperty in XAML code

[00:25:05](https://youtu.be/_sQv3WWtsNY?t=1505) Setting #DataContext of UI element for proper binding

[00:25:46](https://youtu.be/_sQv3WWtsNY?t=1546) How to use notifyPropertyChangedEvent for automatic UI updates

[00:28:00](https://youtu.be/_sQv3WWtsNY?t=1680) How to get property change event triggering caller name automatically with CallerMemberName

[00:32:42](https://youtu.be/_sQv3WWtsNY?t=1962) #Async #Yield #Return Example

[00:34:54](https://youtu.be/_sQv3WWtsNY?t=2094) How to use Task.FromResult and await Task.Delay

[00:36:48](https://youtu.be/_sQv3WWtsNY?t=2208) How to use await keyword for an async ForEach loop

In the modern world, user interfaces (UI) are an integral part of most software applications. Responsive user interfaces are an important factor in providing a great user experience. As a result, developers must create user interfaces that are responsive and interactive. This article will explore how to create responsive user interfaces with C# and .Net Core.

The .Net Core framework provides a number of tools and frameworks for creating user interfaces. These include WPF, Windows Presentation Foundation (WPF), XAML, Windows Presentation Foundation (WPF) and Windows Forms (WinForms). Each of these frameworks have their own advantages and disadvantages, but all of them can be used to create responsive user interfaces.

The WPF framework is the preferred method for creating user interfaces with .Net Core. WPF is an open source, XAML-based, markup language that enables developers to create user interfaces with powerful and dynamic features. WPF is a great choice for creating user interfaces that are both visually appealing and functionally responsive.

WPF also offers a number of powerful features for creating user interfaces. These include the use of data binding, which allows developers to connect UI elements to data sources. This allows developers to quickly and easily create user interfaces that are responsive and interactive.

WPF also offers a number of powerful UI elements. These include the TextBox, ListBox, and Dispatcher.BeginInvoke. These UI elements can be used to create user interfaces that are interactive and responsive.

The Microsoft Community Toolkit is a great resource for creating user interfaces with WPF. This toolkit provides a number of powerful features such as ObservableCollection, ObservableObject, and ObservableProperty. These features can be used to quickly and easily create user interfaces that are responsive and interactive.

The ObservableCollection is a powerful tool that enables developers to quickly and easily bind data to UI elements. This feature allows developers to quickly and easily create user interfaces that are responsive and interactive.

The ObservableProperty is a powerful feature that enables developers to quickly and easily bind data to UI elements. This feature allows developers to quickly and easily create user interfaces that are responsive and interactive.

The NotifyPropertyChangedEvent is a powerful feature that enables developers to quickly and easily bind data to UI elements. This feature allows developers to quickly and easily create user interfaces that are responsive and interactive.

The yield return feature allows developers to quickly and easily create asynchronous code. This feature allows developers to quickly and easily create user interfaces that are responsive and interactive.

The Task.FromResult and Task.Delay features enable developers to quickly and easily create asynchronous code. These features allow developers to quickly and easily create user interfaces that are responsive and interactive.

The async await feature is a great tool for creating asynchronous code.

thumbnail: freepik



### Video Transcription


- [00:00:01](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1) Greetings everyone, I am Dr. Furkan&nbsp; Gözükara. In this video, I am going&nbsp;&nbsp;

- [00:00:05](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=5) to show you how to bind .NET Core 7 WPF user&nbsp; interface elements to code behind observable&nbsp;&nbsp;

- [00:00:11](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=11) fields and automatically get them updated in&nbsp; an asynchronous and non-UI blocking fashion.&nbsp;&nbsp;

- [00:00:16](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=16) To achieve this, I will show you how to&nbsp; utilize observable property from Microsoft&nbsp;&nbsp;

- [00:00:21](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=21) Community Toolkit and MVVM library. Moreover,&nbsp; I will explain how to use NotifyPropertyChanged&nbsp;&nbsp;

- [00:00:28](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=28) event to trigger UI updates automatically.&nbsp; Furthermore, I will demonstrate how to use&nbsp;&nbsp;

- [00:00:34](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=34) Async Yield Return and Random Shared property&nbsp; to generate thread-safe random numbers in an&nbsp;&nbsp;

- [00:00:40](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=40) asynchronous way. But another thing that I am&nbsp; going to explain is how to achieve placeholder&nbsp;&nbsp;

- [00:00:46](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=46) in WPF textboxes. I will show in details how&nbsp; you can add placeholder text to WPF textboxes.&nbsp;&nbsp;

- [00:00:53](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=53) The placeholder feature is not available by&nbsp; default. Let's name this as UI Lecture. Okay.&nbsp;&nbsp;

- [00:01:02](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=62) So, I am composing a WPF application with .NET&nbsp; Core 7 which is the latest version. Okay, first&nbsp;&nbsp;

- [00:01:11](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=71) let's add our textboxes and let's add placeholder&nbsp; text to these textboxes in the best optimal way.&nbsp;&nbsp;

- [00:01:31](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=91) Alright, so now we have two textboxes and in the&nbsp; code behind I will achieve the placeholder text.&nbsp;&nbsp;

- [00:01:39](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=99) Okay, first let's define the&nbsp; placeholder text of the textboxes. Okay.&nbsp;&nbsp;

- [00:02:00](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=120) We are going to set textboxes text to&nbsp; equal to this one in the initialization.&nbsp;&nbsp;

- [00:02:17](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=137) Okay, now we are going to utilize two events of&nbsp; textboxes which are gotFocus and lostFocus. So,&nbsp;&nbsp;

- [00:02:26](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=146) for txtEmail gotFocus we are going to define a&nbsp; new event. Okay, we are doing an event binding.&nbsp;&nbsp;

- [00:02:35](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=155) Whenever txtEmail gotFocus this method will be&nbsp; called. However, I want to make this a generic&nbsp;&nbsp;

- [00:02:44](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=164) method so that I can use same method in both&nbsp; of the textboxes or if I add more textboxes&nbsp;&nbsp;

- [00:02:51](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=171) I can also use on them. So, I will name this&nbsp; as txtGotFocus like this. Okay, now we need to&nbsp;&nbsp;

- [00:03:01](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=181) check from which object, which button this event&nbsp; has come and based on that we can set the text&nbsp;&nbsp;

- [00:03:11](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=191) or not. Alright, so if the default text is, if&nbsp; the written text is equal to our default text we&nbsp;&nbsp;

- [00:03:21](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=201) will set the text of the textbox as empty. So,&nbsp; let's write. Okay, so now we are checking that&nbsp;&nbsp;

- [00:03:31](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=211) if this textbox is equal to our txtEmail&nbsp; then we need to check like this. Equal to&nbsp;&nbsp;

- [00:03:48](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=228) then it has a default text therefore we can set&nbsp; its text as equal to empty like this. However,&nbsp;&nbsp;

- [00:03:58](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=238) as you can see this is not an optimal solution&nbsp; so we can write another method such as&nbsp;&nbsp;

- [00:04:08](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=248) returnDefaultText. This will get&nbsp; the object sender. Alright. So,&nbsp;&nbsp;

- [00:04:18](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=258) in here I will do switch and case and will&nbsp; return the default text. Okay. So, based on the&nbsp;&nbsp;

- [00:04:33](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=273) name of the sender which is a textbox for this&nbsp; one. Okay, what cases do we have? We have case&nbsp;&nbsp;

- [00:04:45](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=285) txtEmail like this and in&nbsp; this case we need to return&nbsp;&nbsp;

- [00:04:53](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=293) _emailPlaceText like this.&nbsp; And if it is txtUsername&nbsp;&nbsp;

- [00:05:05](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=305) then we need to return _userNamePlaceText and&nbsp; we also need to return something for default.&nbsp;&nbsp;

- [00:05:16](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=316) Okay, return like this. Alright, and these breaks&nbsp; will never hit therefore they are like this.&nbsp;&nbsp;

- [00:05:24](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=324) So, I now can modify this method&nbsp; in a more generic way such as that.&nbsp;&nbsp;

- [00:05:40](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=340) Okay, as you can see now I have made it much more&nbsp; generalized and now we need the same for LostFocus&nbsp;&nbsp;

- [00:05:53](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=353) Event. So, let's also set this event as.&nbsp;&nbsp;

- [00:06:00](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=360) Alright, now let's define LostFocus. Okay. I&nbsp; will also name this as txtLostFocus like this.&nbsp;&nbsp;

- [00:06:10](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=370) And in this case what are we going to do is&nbsp; we are going to reset the default text if no&nbsp;&nbsp;

- [00:06:20](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=380) other text has entered. Alright.&nbsp; So, it will be like this. If string&nbsp;&nbsp;

- [00:06:29](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=389) is null or empty. Alright, let's&nbsp; remove the parentheses. Okay, then,&nbsp;&nbsp;

- [00:06:42](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=402) by the way we should also trim this if someone&nbsp; enters empty character. Yeah. We will set the&nbsp;&nbsp;

- [00:06:51](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=411) text as equal to default text. Alright, so what&nbsp; are we doing here is we have defined a return&nbsp;&nbsp;

- [00:07:03](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=423) default text so that we can know according to&nbsp; which text box we have the placeholder text. And&nbsp;&nbsp;

- [00:07:13](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=433) we have defined two events which are gotFocus and&nbsp; lostFocus like this. And when we gotFocus we will&nbsp;&nbsp;

- [00:07:22](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=442) check that if a different text is entered or not&nbsp; and if lostFocus it will be the same principle.&nbsp;&nbsp;

- [00:07:30](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=450) So, let's run our application and test it. We&nbsp; can also put a breakpoint to see how they behave.&nbsp;&nbsp;

- [00:07:38](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=458) Okay, so when I click it, the first text box&nbsp; which is the username, now we can see the sender&nbsp;&nbsp;

- [00:07:47](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=467) and let's see if we can see in the debug mode.&nbsp; Okay, just never mind, I will enter inside the&nbsp;&nbsp;

- [00:07:55](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=475) return default text and in here, yes, the name&nbsp; is txtUsername so it will return username place&nbsp;&nbsp;

- [00:08:02](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=482) text and if it is equal to placeholder text,&nbsp; the default one, now I will set text like this&nbsp;&nbsp;

- [00:08:09](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=489) and it is like that. Okay, now we got&nbsp; lostFocus in the, which one if you ask,&nbsp;&nbsp;

- [00:08:20](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=500) in the txtUsername and we will now return the same&nbsp; and since the text was already empty, therefore we&nbsp;&nbsp;

- [00:08:32](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=512) did set it like this, okay. Okay, now you see&nbsp; they are working, let's add something different&nbsp;&nbsp;

- [00:08:38](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=518) and yes, and something different here. Okay, so&nbsp; we have, as you can see, achieved the placeholder&nbsp;&nbsp;

- [00:08:46](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=526) feature that you can find in HTML in the WPF&nbsp; text boxes. Now, we can move our next stage.&nbsp;&nbsp;

- [00:08:59](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=539) Okay, before moving to next stage, I am going&nbsp; to also show you another cool thing. This is&nbsp;&nbsp;

- [00:09:05](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=545) the thing that you can do in the newer version&nbsp; of C-Sharp programming language. You can define,&nbsp;&nbsp;

- [00:09:11](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=551) you can do the unboxing with as keyword like&nbsp; this, sender as text box. Okay, so you see it&nbsp;&nbsp;

- [00:09:20](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=560) looks more clear if you ask me. Okay, okay,&nbsp; working. Now, let's move to the next stage&nbsp;&nbsp;

- [00:09:34](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=574) with adding a list box. In this list&nbsp; box, I will display the inserted&nbsp;&nbsp;

- [00:09:43](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=583) / added username and emails. Okay, however, for&nbsp; doing that, I will use ObservableCollection. So,&nbsp;&nbsp;

- [00:09:54](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=594) whenever I modify ObservableCollection, the&nbsp; list box will get updated automatically. Okay,&nbsp;&nbsp;

- [00:10:02](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=602) all right, let's name this button as add user.&nbsp; Okay, name add user, and let's compose click&nbsp;&nbsp;

- [00:10:15](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=615) event. Okay, for achieving that, we need&nbsp; an ObservableCollection. I will make it as&nbsp;&nbsp;

- [00:10:27](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=627) ObservableCollection. It will hold string data,&nbsp; and let's name it as ListBoxContent like this.&nbsp;&nbsp;

- [00:10:44](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=644) Okay, let's initialize it. All right, now&nbsp; we need to bind this element to our list box&nbsp;&nbsp;

- [00:10:55](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=655) as an item source. Okay, so how can I&nbsp; do that? I can do that both in the code&nbsp;&nbsp;

- [00:11:03](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=663) behind or in the XAML. So, for this one, I&nbsp; will do it in the code behind. All right, so&nbsp;&nbsp;

- [00:11:14](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=674) let's we need to also add a name to our list box&nbsp; to access it. Let's call it as display users.&nbsp;&nbsp;

- [00:11:31](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=691) Let's make it like display users. Okay, display&nbsp; users.itemsSource equal to ListBoxContent.&nbsp;&nbsp;

- [00:11:44](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=704) Since listbox content is observable collection&nbsp; type, whenever an item is added or removed,&nbsp;&nbsp;

- [00:11:52](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=712) it will notify wherever it is bind.&nbsp; Okay, so in this add user click, I will&nbsp;&nbsp;

- [00:12:04](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=724) add users to list box content like this.&nbsp; Okay, let's perhaps let's use insert method,&nbsp;&nbsp;

- [00:12:15](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=735) and I will insert into zero index. And let's&nbsp; insert as txtUserNameText. Okay, and txtEmailText.&nbsp;&nbsp;

- [00:12:36](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=756) Okay, you see I am not adding anything into list&nbsp; box. What advantage this one has? If my method&nbsp;&nbsp;

- [00:12:46](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=766) were running in a sub-thread, then it would still&nbsp; work without causing any errors. I wouldn't be&nbsp;&nbsp;

- [00:12:55](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=775) need to use dispatcher event. Okay, you see it&nbsp; is working. All right. For example, we can test&nbsp;&nbsp;

- [00:13:06](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=786) if our method is working in sub threads or not.&nbsp; All right, private static void addRandomValues.&nbsp;&nbsp;

- [00:13:26](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=806) Okay, in here, I will add&nbsp;&nbsp;

- [00:13:34](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=814) Random.Shared next. Random.Shared is&nbsp; a multi-thread safe, you see a thread&nbsp;&nbsp;

- [00:13:42](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=822) safe property that you can use like this.&nbsp; All right, we need to set it as toString.&nbsp;&nbsp;

- [00:13:55](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=835) Lets also formatted. So, in here, I will call&nbsp; Task.Factory.StartNew. I don't need to wait for&nbsp;&nbsp;

- [00:14:07](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=847) this task to be executed or started. Whenever&nbsp; they get started, it will just work. Okay,&nbsp;&nbsp;

- [00:14:20](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=860) it's not auto completing. All&nbsp; right, I will just do it myself.&nbsp;&nbsp;

- [00:14:30](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=870) Okay, now this method call will work in a&nbsp; sub-thread, not in the main thread. Therefore,&nbsp;&nbsp;

- [00:14:39](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=879) if I wanted to access my&nbsp; list box, let me show you.&nbsp;&nbsp;

- [00:14:49](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=889) Okay, by the way, since this is a static&nbsp; method, I can't just directly access it.&nbsp;&nbsp;

- [00:14:54](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=894) To be able to access it, I need a reference&nbsp; and like this and from here. Okay, items,&nbsp;&nbsp;

- [00:15:06](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=906) display users, items, add. Right, let's add&nbsp; anything because it will throw an error.&nbsp;&nbsp;

- [00:15:17](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=917) This will say that another thread can't access&nbsp; another thread's attributes. Let me show you.&nbsp;&nbsp;

- [00:15:28](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=928) Okay, we got an invalid operation exception&nbsp; happening inside here. So, you see,&nbsp;&nbsp;

- [00:15:36](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=936) no items are added. Okay, actually, if you put&nbsp; a breakpoint here, it should show us the error.&nbsp;&nbsp;

- [00:15:47](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=947) Okay, now I can see the error here. Let&nbsp; me show you. Okay, where is the error?&nbsp;&nbsp;

- [00:16:01](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=961) All right, it is surpassing the error,&nbsp; so it is not throwing the error.&nbsp;&nbsp;

- [00:16:19](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=979) Okay, now since I clicked Common Language Runtime&nbsp; Exceptions, I am able to see the exception thrown.&nbsp;&nbsp;

- [00:16:26](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=986) It says operation is not valid while item&nbsp; source is in use. Access and modify elements&nbsp;&nbsp;

- [00:16:31](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=991) with item source control in set. Okay, even if&nbsp; it weren't the case, let me show. Now when I try.&nbsp;&nbsp;

- [00:16:49](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1009) Okay, you see the calling thread cannot access&nbsp; this object because it has different threads own&nbsp;&nbsp;

- [00:16:55](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1015) it. In a multi-threaded environment, you can't&nbsp; just modify elements of a list box. Also, using&nbsp;&nbsp;

- [00:17:13](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1033) an observable collection is a better way, if you&nbsp; ask me, in many cases, so let's just remove this.&nbsp;&nbsp;

- [00:17:20](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1040) Okay, now let's see if it is working. Okay.&nbsp;&nbsp;

- [00:17:31](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1051) Oh, it looks like this type of object is&nbsp; not also supporting observable collection.&nbsp;&nbsp;

- [00:17:40](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1060) So we still need to use&nbsp; dispatcher for synchronization.&nbsp;&nbsp;

- [00:17:51](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1071) Okay, I will use beginInvoke. And okay.&nbsp;&nbsp;

- [00:18:00](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1080) Okay, new action. All right, like this. And one&nbsp; more thing, we need to get dispatcher from the&nbsp;&nbsp;

- [00:18:14](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1094) main window. All right, and also I need&nbsp; to write this code inside the dispatcher.&nbsp;&nbsp;

- [00:18:21](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1101) So it turns out that I was expecting this to be&nbsp; actually thread safe, but it didn't. All right,&nbsp;&nbsp;

- [00:18:31](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1111) as you can see, now it is working without&nbsp; blocking UI and fully asynchronously.&nbsp;&nbsp;

- [00:18:37](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1117) Anyway, I will just keep this, so you&nbsp; can also check it out later if you want.&nbsp;&nbsp;

- [00:18:44](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1124) All right, and as a next thing, let's&nbsp; add an event trigger, but for what?&nbsp;&nbsp;

- [00:18:56](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1136) I am going to add a label here, and I&nbsp; will say that this label will display&nbsp;&nbsp;

- [00:19:05](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1145) number of elements. Okay, inside the list box,&nbsp;&nbsp;

- [00:19:15](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1155) I will bind it to another field. Okay, so let's&nbsp; say numberOfElementsLabel. All right. Okay,&nbsp;&nbsp;

- [00:19:37](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1177) as a first way, I will show the easier way&nbsp; with Microsoft Toolkit MVVM. Let me show you.&nbsp;&nbsp;

- [00:19:47](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1187) Okay, let's search it in the NuGet package.&nbsp; Okay, you see we have Microsoft Toolkit MVVM.&nbsp;&nbsp;

- [00:19:56](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1196) And we also need to install Microsoft Community&nbsp; Toolkit, other than the MVVM. Okay, Community&nbsp;&nbsp;

- [00:20:05](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1205) Toolkit is named like this, Community&nbsp; Toolkit Common. Okay, here, this one.&nbsp;&nbsp;

- [00:20:26](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1226) All right, so in this case, I am going to define&nbsp; an observable field. Okay, so let's say public int&nbsp;&nbsp;

- [00:20:44](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1244) number, by the way, I will&nbsp; make it like this, number of&nbsp;&nbsp;

- [00:20:53](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1253) elements. I will tag this, attribute&nbsp; this with ObservableProperty. All right,&nbsp;&nbsp;

- [00:21:09](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1269) and this will generate automatic code if you ask&nbsp; where. Okay, if I remember it, let's save it.&nbsp;&nbsp;

- [00:21:25](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1285) Okay, by the way, this has to be inside&nbsp; a public partial class, like this. Class,&nbsp;&nbsp;

- [00:21:36](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1296) let's name it as ObserveExample. All right,&nbsp; inside it, I will set it like this. And this&nbsp;&nbsp;

- [00:21:49](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1309) has to be ObservableObject, all right. And now,&nbsp; when we rebuild, let's rebuild it. Okay, and,&nbsp;&nbsp;

- [00:22:08](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1328) okay, now it has opened the source generation,&nbsp; automatic source generation. So you see,&nbsp;&nbsp;

- [00:22:16](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1336) the Microsoft Toolkit MVVM source generator has&nbsp; generated this, another public partial class&nbsp;&nbsp;

- [00:22:25](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1345) for us. And inside it, we have now public&nbsp; int number of elements, as you can see.&nbsp;&nbsp;

- [00:22:32](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1352) And it has the onPropertyChanged event, binded&nbsp; automatically, and other things which are&nbsp;&nbsp;

- [00:22:40](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1360) necessary. Now, this is, actually this, name it&nbsp; as this, number of elements, is an observable&nbsp;&nbsp;

- [00:22:52](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1372) property that we can use. Actually,&nbsp; we can make this a private as well,&nbsp;&nbsp;

- [00:22:57](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1377) because this generated source code is public,&nbsp; okay. So it handles that part for us as well. Now,&nbsp;&nbsp;

- [00:23:05](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1385) what we need to do is, we need to bind this&nbsp; into that element. Okay, let me show you.&nbsp;&nbsp;

- [00:23:19](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1399) Okay, now, instead of&nbsp; content, we will use binding,&nbsp;&nbsp;

- [00:23:25](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1405) like this, binding. And I will bind it to, let me&nbsp; show, number of elements, like this. By the way,&nbsp;&nbsp;

- [00:23:40](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1420) I need to set the context of this, data context&nbsp; equal to this, otherwise it can't know. Alright,&nbsp;&nbsp;

- [00:23:49](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1429) and now we need to modify this property, so that&nbsp; we can know it is working or not. So whenever&nbsp;&nbsp;

- [00:24:01](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1441) I click add user click, I will increase it by&nbsp; one. This is just for illustration. Okay, and&nbsp;&nbsp;

- [00:24:14](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1454) it says it doesn't exist,&nbsp; but it does exist, actually.&nbsp;&nbsp;

- [00:24:19](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1459) Yeah, the reason is, we need to define that&nbsp; object in observable, in our main window.&nbsp;&nbsp;

- [00:24:32](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1472) Actually, we need to, okay, we need to generate&nbsp; an instance of this object, so that we can use it.&nbsp;&nbsp;

- [00:24:39](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1479) Let's say,&nbsp;&nbsp;

- [00:24:44](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1484) observable object. Okay, and in here,&nbsp; we have number of elements, okay.&nbsp;&nbsp;

- [00:24:56](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1496) And now, I need to, okay, now we need to bind it,&nbsp; and here comes the tricky part. To binding it,&nbsp;&nbsp;

- [00:25:07](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1507) we need to bind the data context of label.&nbsp;&nbsp;

- [00:25:12](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1512) Okay, like this, the class instance, that we&nbsp; have generated, observable example. And now,&nbsp;&nbsp;

- [00:25:20](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1520) since the data context of this particular UI&nbsp; element will be instance of our observable class,&nbsp;&nbsp;

- [00:25:32](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1532) now I can just bind its element, like this, in&nbsp; the content, alright. Okay, now it is working,&nbsp;&nbsp;

- [00:25:44](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1544) as you can see. And there is one another&nbsp; methodology, which is notifyPropertyChangedEvent.&nbsp;&nbsp;

- [00:25:55](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1555) For illustrating it, I will add another&nbsp; content, and another method, alright, name,&nbsp;&nbsp;

- [00:26:08](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1568) another, let's say, number. Okay, to be able&nbsp; to achieve this, we need to first inherit&nbsp;&nbsp;

- [00:26:20](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1580) inotifyPropertyChangedAttribute, or, okay, not&nbsp; attribute, but inotifyPropertyChanged, and, okay,&nbsp;&nbsp;

- [00:26:33](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1593) this interface requires adding a new reference,&nbsp; which is using system component model. Okay,&nbsp;&nbsp;

- [00:26:44](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1604) now it is giving us an error, because it says that&nbsp; you have inherited this interface, however, you&nbsp;&nbsp;

- [00:26:52](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1612) didn't implement its necessity, which is, when we&nbsp; go to definition, we can see, I believe, which is,&nbsp;&nbsp;

- [00:26:59](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1619) it requires an event PropertyChangedEventHandler.&nbsp; Okay, so this is a necessity that we need to have,&nbsp;&nbsp;

- [00:27:08](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1628) okay, let's define it in the bottom,&nbsp; public event PropertyChangedEventHandler,&nbsp;&nbsp;

- [00:27:16](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1636) like this, and we also need to write this&nbsp; method, I wonder if it is auto-completing,&nbsp;&nbsp;

- [00:27:26](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1646) okay, there is no auto-completion, I will write&nbsp; the method myself, so the method will be private&nbsp;&nbsp;

- [00:27:32](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1652) void notify, this name is totally from us,&nbsp; propertyChanged, okay, now you can give the&nbsp;&nbsp;

- [00:27:41](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1661) property name, or you can automatically get it as&nbsp; well, probably this is available only in the newer&nbsp;&nbsp;

- [00:27:49](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1669) version of C Sharp, okay, CallerMemberName, and&nbsp; by optional, we can set property name like this,&nbsp;&nbsp;

- [00:27:58](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1678) okay, so if we don't provide the optional&nbsp; property name, then it will get its name&nbsp;&nbsp;

- [00:28:08](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1688) automatically from the CallerMemberName,&nbsp; then if, okay, this propertyChanged,&nbsp;&nbsp;

- [00:28:17](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1697) okay, is not equal, then I will say that&nbsp; propertyChanged, you see this is an event, this,&nbsp;&nbsp;

- [00:28:29](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1709) this is the this that the CallerMemberName or the&nbsp; property name, then new propertyChangedEventArgs&nbsp;&nbsp;

- [00:28:41](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1721) and the property name, okay, so this will&nbsp; also let us notify the UI thread elements,&nbsp;&nbsp;

- [00:28:55](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1735) the binded elements. For this to work,&nbsp; we need to have a property like this,&nbsp;&nbsp;

- [00:29:01](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1741) and we need to have its get and set method,&nbsp; I will say this as randomly generated string,&nbsp;&nbsp;

- [00:29:12](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1752) okay, let's make it a string, and&nbsp; we also need to have a private&nbsp;&nbsp;

- [00:29:20](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1760) value of this when we are setting it,&nbsp; yes, it's a necessity, I believe, okay,&nbsp;&nbsp;

- [00:29:31](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1771) string. In the get method, we will just return the&nbsp; randomly generated string, and in the set method,&nbsp;&nbsp;

- [00:29:44](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1784) this is the tricky part, okay, let me show. We&nbsp; will set value equal to new value, I mean the&nbsp;&nbsp;

- [00:29:56](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1796) randomly generated string equal to value, and&nbsp; we will call our notify propertyChangedEvent,&nbsp;&nbsp;

- [00:30:05](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1805) okay, so I don't need to provide name, it will be&nbsp; automatically get, and there is one final thing.&nbsp;&nbsp;

- [00:30:13](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1813) I need to bind this label value to this property.&nbsp; If you don't bind it, this event will never fire,&nbsp;&nbsp;

- [00:30:26](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1826) okay. For example, let me show what I mean,&nbsp; this is another thing that you need to solve.&nbsp;&nbsp;

- [00:30:33](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1833) I wonder if this will automatically work&nbsp; in this case, yeah, let's try it here.&nbsp;&nbsp;

- [00:30:40](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1840) Okay, I will try it in the sub-thread,&nbsp; I didn't try this previously.&nbsp;&nbsp;

- [00:30:50](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1850) Okay, yeah, it says that we can't just&nbsp; access it because this is an instance field,&nbsp;&nbsp;

- [00:31:01](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1861) so let's try it like this, yes, and okay,&nbsp;&nbsp;

- [00:31:10](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1870) by the way, I'm not sure if this will require&nbsp; dispatcher or not, okay, the propertyChangedEvent&nbsp;&nbsp;

- [00:31:16](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1876) is null, as you can see, why? Because we didn't&nbsp; bind it to our property yet, so let's bind it,&nbsp;&nbsp;

- [00:31:28](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1888) okay, binding, okay,&nbsp;&nbsp;

- [00:31:39](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1899) randomly generated string like this,&nbsp; and let's retry. By the way, we will&nbsp;&nbsp;

- [00:31:45](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1905) be trying to change it in the sub-thread,&nbsp; so I'm not sure if it will work or not.&nbsp;&nbsp;

- [00:31:52](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1912) Okay, propertyChanged is not anymore null,&nbsp; as you can see, because we did bind it,&nbsp;&nbsp;

- [00:31:57](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1917) and nice. So you see, this method&nbsp; works in the sub-threads as well,&nbsp;&nbsp;

- [00:32:06](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1926) because, I think I know the reason, because this&nbsp; event is already working in the main thread,&nbsp;&nbsp;

- [00:32:14](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1934) in the UI thread, therefore, it is not throwing us&nbsp; any error. So this is the second way that you can&nbsp;&nbsp;

- [00:32:21](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1941) bind elements, bind UI elements into the code&nbsp; behind variables, and whenever the code behind&nbsp;&nbsp;

- [00:32:29](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1949) variable is updated, changed, it will notify the&nbsp; UI to update its, to get its updated, alright.&nbsp;&nbsp;

- [00:32:43](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1963) Okay, and, okay, one final thing is left in this&nbsp; lecture, which is Asynchronous Yield Return, okay.&nbsp;&nbsp;

- [00:33:05](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1985) So, okay, in this case, for Asynchronous&nbsp; Yield Return, yeah, we can use the observable&nbsp;&nbsp;

- [00:33:15](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=1995) collection. This button will be async, okay,&nbsp; and I'm going to write another async method.&nbsp;&nbsp;

- [00:33:36](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2016) It will return string. Okay,&nbsp; private static, returnRandNumber.&nbsp;&nbsp;

- [00:33:42](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2022) By the way, this method will be also async,&nbsp;&nbsp;

- [00:33:46](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2026) okay, and what does it do, what will it do?&nbsp; It will return 10 numbers, okay, however, how?&nbsp;&nbsp;

- [00:33:59](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2039) It will return 10 numbers from another&nbsp; method called, which will be private static&nbsp;&nbsp;

- [00:34:06](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2046) string, actually, this can be,&nbsp;&nbsp;

- [00:34:11](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2051) yeah, let's just don't change it. Private&nbsp; static string, return numbers, or let's say,&nbsp;&nbsp;

- [00:34:24](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2064) returnRandomNumberStringSafely. Okay, this will&nbsp; return Random.Shared.Next().ToString("N0").&nbsp;&nbsp;

- [00:34:36](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2076) And in here, we will return yield,&nbsp; return, return number, safely. However,&nbsp;&nbsp;

- [00:34:45](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2085) we want this method to be asynchronous. Therefore,&nbsp; I will do yield return Task.FromResult, okay,&nbsp;&nbsp;

- [00:34:59](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2099) like this. And I will use await Task.Delay, so it&nbsp; will return numbers with 500 milliseconds. Okay,&nbsp;&nbsp;

- [00:35:15](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2115) and it will be like this. By the way, since&nbsp; this is async, it has to return a task.&nbsp;&nbsp;

- [00:35:23](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2123) So I will make it as IAsyncEnumerable. All right,&nbsp; and task, okay, and string. Why did I make it&nbsp;&nbsp;

- [00:35:43](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2143) async enumerable, IAsyncEnumerable,&nbsp; because yield return will return whenever&nbsp;&nbsp;

- [00:35:53](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2153) a unique iteration, an iteration has completed,&nbsp; okay. So it will be like an enumeration.&nbsp;&nbsp;

- [00:36:04](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2164) And inside this button, I am going to add&nbsp; generated, okay, elements into list box content.&nbsp;&nbsp;

- [00:36:17](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2177) By the way, currently, this will still work in&nbsp; the main thread, so I think it should work fine.&nbsp;&nbsp;

- [00:36:26](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2186) So for each return rand number method&nbsp; call, okay, let's say var rand loop,&nbsp;&nbsp;

- [00:36:42](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2202) and let's add it to our list box, like this.&nbsp; Okay, so with each 500 miliseconds, by the way,&nbsp;&nbsp;

- [00:36:52](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2212) I have to await this, so I need to await this&nbsp; like this, all right, and okay. What am I missing,&nbsp;&nbsp;

- [00:37:06](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2226) oh, I need to await for each, not inside here,&nbsp; of course. Okay, since this was IAsyncEnumerable,&nbsp;&nbsp;

- [00:37:18](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2238) I have to await ForEach, and it says now, it&nbsp; is missing the index, so I will just use add.&nbsp;&nbsp;

- [00:37:29](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2249) Okay, now, okay, what we are missing.&nbsp; Oh, this will return a task string,&nbsp;&nbsp;

- [00:37:40](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2260) therefore, and we are not using an&nbsp; await here, if you use await like this,&nbsp;&nbsp;

- [00:37:51](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2271) okay, it is not working. So we need to get result&nbsp; of the task, okay, now, let's run it. Okay,&nbsp;&nbsp;

- [00:38:00](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2280) for every 500 milliseconds, you see, we are&nbsp; getting a new number inserted into our list box,&nbsp;&nbsp;

- [00:38:07](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2287) and the user interface is fully interactive, as&nbsp; you can see, I can also click this. Like this.&nbsp;&nbsp;

- [00:38:20](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2300) all right. Are there anything&nbsp; else that I want to mention?&nbsp;&nbsp;

- [00:38:30](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2310) Okay, I think this is for all for today. If you&nbsp; have any questions, please ask them in the comment&nbsp;&nbsp;

- [00:38:39](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2319) sections, please like and subscribe our video, if&nbsp; you haven't already, okay. And one final request&nbsp;&nbsp;

- [00:38:49](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2329) that I have: we have opened a Patreon page, please&nbsp; support us in here, if it is possible for you.&nbsp;&nbsp;

- [00:38:59](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2339) The entire source code of this application&nbsp; will be posted for our members, of course,&nbsp;&nbsp;

- [00:39:06](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2346) you can type it yourself. However, if you support&nbsp; us, we would appreciate very much, and it would&nbsp;&nbsp;

- [00:39:16](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2356) enable me to generate better videos and&nbsp; produce more better videos. It could allow&nbsp;&nbsp;

- [00:39:24](https://www.youtube.com/watch?v=_sQv3WWtsNY&t=2364) me to become a full-time content producer.&nbsp; Hopefully see you later in the next video.
