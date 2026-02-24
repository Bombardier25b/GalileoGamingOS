# GalileoGamingOS
A rust-centric 64 bit gaming operating system designed with security and privacy in mind.

Starting in June 2025 I had gotten deep into the problem of how to make an operating system exactly what I wanted it to be. I tried custom Ubuntu ISOs, coding custom scripts within operating systems, everything you could think of. However, there was one option that did not come to mind, why not build my own operating system.

**The inital planning**
Turns out that this was an incredibly difficult thing to plan. From bootloader, kernel, drivers, to visuals. Well let's start with the reason behind rust-centric. Honestly there are three main reasons for this choice. The first is that I hate coding in C. The second reason being that Rust in much newer than C, which most operating systems are written in, resulting in more efficient development. Thirdly, Rust offers huge advantages in memory safety and overall security.

Now let's get into the more important details. This operating system was intended to replace my main OS on my desktop. That being said if I want to game or run any other programs on it we need to go 64-bit, so that choice was easy. With security in mind I hope to eventually run secure boot. This can also be helpful if I want to dual boot Windows or Linux alongside GGOS. Both of these points lead me into UEFI booting.

The most difficult part of this project is the Kernel. I have zero experience making a kernel let alone a secure one so where do I even start. Well at first I figured why not just make that in full rust as well, terrible idea, this made me hate my life for a minute. So let's do what hurts me less which happens to be writing most of the kernel in C lmao.

Storage is also an easy thing to figure out, since I am already familiar with Linux and how it deals with storage I figured I will just stick with ext4. Not only is ext4 already proven but if I can get Steam to work then I already know that Steam can read ext4 for libraries pretty easily.

My nightmare and the topic I still have not gotten to is display drivers. Eventually I need to be able to see right? Well it seems right now that I will go with some form of built in Vulkan support. Don't ask me how cause I haven't gotten that far yet.

Update February 24, 2026 - 2:19 CST
For compatability I have decided to go with a Linux kernel. This will solve all my issues, sortof, in terms of drivers and all.
