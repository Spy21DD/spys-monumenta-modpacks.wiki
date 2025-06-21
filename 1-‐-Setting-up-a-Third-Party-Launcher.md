# Why Do I Need a Third-Party Launcher?
TL;DR: for convenience.\
For a longer explanation, any third party launcher worth its salt will have at least these three things that make it better than the vanilla Minecraft launcher:
1. It offers greater convenience than the vanilla launcher's "installations" system for downloading, installing, and managing modifications 
2. It will have faster loading times because it doesn't have the Minecraft launcher's built in telemetry and other bloat/spooky features
3. It is open-source and thus easy to modify and troubleshoot

The following sections detail two launchers that I personally recommend, and both will work with my modpacks.

# Prism
Website: https://prismlauncher.org \
See also: https://prismlauncher.org/wiki/ \
**Important Note:** If you have an NVIDIA graphics card, you should use this launcher specifically. Due to a bug introduced with NVIDIA driver version 526.47 and later, running the Sodium modification with Minecraft causes frequent crashes while rendering the game. Prism gets around this issue by hiding which version of Minecraft you're running from your graphics driver. Please read [the original Issue post](https://github.com/CaffeineMC/sodium-fabric/issues/1486) and [this follow-up from the head maintainer](https://github.com/CaffeineMC/sodium-fabric/issues/1486#issuecomment-1347970370) for more information.

Prism is a full-featured third-party Minecraft launcher that allows you to install multiple different "instances" of Minecraft (and associated mods) without having to manually move folders around. It offers numerous ways to customize experience and is suitable for experienced modification users. It is an open-source fork of PolyMC, which itself is a fork of MultiMC. Both of those launchers do work for our purposes, but I recommend Prism as the community surrounding it has a robust code of conduct that deters drama that has happened in the past.

## Instructions
1. Use the above link and download a copy of the launcher for your OS and computer architecture. If you are using Windows, you may need to install an associated Microsoft Visual C++ Redistributable 2022 if you don't already have it. You will need administrator permissions to do so. If you're not sure what your architecture is, Windows has the information located in the Settings app -> System -> About -> System type.
2. (Optional) If you needed to install the Microsoft Visual C++ Redistributable 2022 file, you will need to restart your computer.
3. Run the downloaded .exe file. You will need administrator permissions to do so.
4. Allow the app to use the default settings while installing. If you know what it means, you may want to check the box for shell Open-With associations.
5. When you open the launcher for the first time, select your desired language.
6. If Prism does not detect a version of Java, you will be required to select a default version. In the rare circumstance where you have no versions of Java installed, follow these substeps:
* Visit https://adoptium.net/temurin/releases/
* Click "All Versions" then in the dropdown boxes select your OS and architecture. Depending on the Minecraft version(s) you will use, select the corresponding version in the "Version" dropdown box and download the corresponding Java Runtime Environments (JRE) version as a .msi file (if you're on MacOS or Linux, you will need to use a package manager or the .zip file instead):
  * Minecraft 1.16.5 and below: 8 - LTS
  * Minecraft 1.17.*: 16
  * Minecraft 1.18.*: 17 - LTS
  * Minecraft 1.20.5 and above: 21 - LTS
* Run the .msi file with administrator permissions.
* Allow the installer to run with the default settings, but make sure it sets your JAVA_HOME environment variable and associates .jar files.
7. Select your desired icons, widgets, and cat on the following screen (yes, the cat is important).
8. In the top right corner of the launcher click on the "Accounts" button and select "Manage Accounts..." from the dropdown.
9. Click the "Add Microsoft" button in the top right corner. This will open a new tab in your default internet browser which directs you to Microsoft's account login service. This is normal. It is normal to be wary of this screen as you may have heard that malicious actors can steal your account credentials using this method, but this is a program you can trust. Paste the code listed in the app into the Microsoft login website, then use your Microsoft credentials to log in and allow the app to use the requested permissions.

# Modrinth 
Website: https://modrinth.com/app \
See also: https://docs.modrinth.com/

The Modrinth App interfaces directly with the Modrinth website to deliver a seamless user experience. It functions similarly to other third-party launchers but it is specifically tailored for Modrinth content, much like Overwolf is for CurseForge. The project is open source and features integrations with the Modrinth website so that you can stay up to date with the content you download and use.

## Instructions
1. Use the above link and download a copy of the app for your OS and architecture. The website attempts to determine your computer's specifications automatically; if it doesn't, Windows has the information located in the Settings app -> System -> About -> System type.
2. Run the downloaded .msi file. You will need administrator permissions to do so.
3. Allow the app to use the default settings while installing.
4. When you first open the app, it will prompt you to "Get started". Click on that button.
5. You will be prompted to sign into Minecraft. When you click on the green "Sign in" button, this will open a new tab in your default internet browser which directs you to Microsoft's account login service. This is normal. It is normal to be wary of this screen as you may have heard that malicious actors can steal your account credentials using this method, but this is an app you can trust. Paste the code listed in the app into the Microsoft login website, then use your Microsoft credentials to log in and allow the app to use the requested permissions.
6. Return to the Modrinth app. You will be prompted to log in with your Modrinth account. If you do not have one, you may make one or skip this step.
7. The app will now give you a tutorial of its features. You may choose to follow along or skip it.
