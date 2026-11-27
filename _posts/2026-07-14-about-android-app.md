---
title: "about android app"
date: 2026-07-14
tags: [automation, kakao-automation, ai, android]
layout: post
---

_This is part of the [kakao-agent](/blog/about-kakao-agent) project - a pipeline that transcribes YouTube videos, summarizes them with AI, and posts the result to KakaoTalk._

<div class="ai-summary" markdown="1">
The post describes **KakaoAgentApp3**, an Android app that keeps the phone's message files in sync with a GitHub repository and handles `agent-messenger` login for the kakaotalk automation.

The automation sends messages from text files on disk. The desktop pipeline pushes those files to GitHub, so the app's job is to pull the branch and copy the repo from its private data folder into a shared folder, mirroring deletes and restores.

It is built with **Kotlin and Jetpack Compose**. `JGit` handles the git actions, and `agent-messenger` login runs through the Termux `RUN_COMMAND` activity. The UI saves credentials for one-click re-auth, needed every few days when the session expires, and reads the passcode from `agent-messenger auth login` so it can be typed into kakaotalk.

Next is automating the branch pull through an activity that can be invoked with `am`, though `git` currently fails to pull while the app runs in the background.

**In short:** the phone-side half of the kakaotalk automation.
</div>

## what it is

as part of the kakaotalk messaging automation, there was a need to manage files and configurations on the mobile side. for that, i had ai build an app. the primary function of the app is to ensure the phone has the right files which contain the messages to be automatically pushed. it does this by pulling the latest github branch of a specific repository, to which files are pushed to. the application also provides a graphical interface to authenticate with `agent-messenger` - every few days the authentication expires so the current workaround is to manually redo it.

the app is just called `KakaoAgentApp3` for now.

## why it exists

the automation for sending kakaotalk messages requires the messages to be on disk as text files. the files are generated using the kakao-agent application. i opted to use github as a way to sync the files, so that the app on the phone just needs to pull the branch to get the latest files.


## how it works

the app is built by ai - it uses jetpack compose in kotlin. `JGit` is the library for managing the git actions, and `agent-messenger` login is done through the termux `RUN_COMMAND` activity.

the repo is cloned to the application's private data folder, then copied to a shared folder. changes to the files (delete/restore) are mirrored.

## progress

the next step is to add a way to automate the branch pulling - ai added an activity which can then be invoked using `am` from an external script, however i'm facing an issue where it seems as if `git` cannot pull when the running application is in the background - throwing an error.

![about-android-app-1](/assets/images/about-android-app-1.png)
*it's possible to switch between branches. also the flavour text hasn't been updated lol.*

![about-android-app-2](/assets/images/about-android-app-2.png)

![about-android-app-3](/assets/images/about-android-app-3.png)
*there is file management, however this isn't really used as much as i thought it would be. instead the files are manually deleted when necessary*

![about-android-app-4](/assets/images/about-android-app-4.png)
*the config screen where credentials can be saved, to one-click complete auth with `agent-messenger`. the screen also reads the output of `agent-messenger auth login` for the passcode value, and shows it on screen for the user to type into kakaotalk*