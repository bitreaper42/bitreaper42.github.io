---
layout: post
title: "Chrome Was Taking Up Nearly 8 GB on My Laptop. Here's What I Found."
date: 2026-11-28 10:50:00 +0530
categories: [investigation, storage]
tags: [windows, chrome, storage, optimization]
---

I recently noticed that my Windows laptop's C: drive was running out of space. What made it confusing was that it had been ages since I logged into Windows & the two games installed on my laptop were already on a separate drive.

So, what was consuming all that space?

I started investigating, going through the largest directories on my C: drive. Eventually, I stumbled upon something unexpected inside Google Chrome's user-data directory: **a folder named `OptGuideOnDeviceModel` occupying nearly 8 GB.**

I hadn't knowingly downloaded anything of that size through Chrome.

Here's how I found it.

## Tracking down the storage

I started by checking Windows' storage breakdown, but the usual categories weren't particularly helpful in identifying the actual files responsible.

Instead, I used PowerShell to inspect the largest directories on my C: drive.

The investigation led me to:

```text
C:\Users\envy\AppData\Local\Google\Chrome\User Data
```

Chrome's user-data directory was occupying approximately 14.31 GB.

I started inspecting its largest subdirectories, expecting to find browser caches or other temporary files. But one directory immediately stood out:

```text
OptGuideOnDeviceModel
```

It was occupying approximately **7.96 GB**.

## What is `OptGuideOnDeviceModel`?

The directory contained versioned subdirectories with files such as:

```text
OptGuideOnDeviceModel/
├── 2025.8.8.1141/
│   └── weights.bin
└── 2025.8.21.1028/
    ├── weights.bin
    └── cache.bin
```

The directory name and the presence of `weights.bin` files strongly suggest that this is storage associated with Chrome's on-device model functionality.

In other words, Chrome had model-related data stored locally on my laptop.

I hadn't knowingly initiated a download of nearly 8 GB of model data !! and I couldn't immediately identify which Chrome feature had downloaded these files or under what circumstances.

That's what made this discovery particularly interesting.

## Reclaiming the storage

**I recovered approximately 7.67 GB of storage just by removing that one directory.**

The directory itself measured 7.96 GB, so the two measurements aren't identical. However, the increase in reported free space confirms that the cleanup reclaimed a substantial amount of storage.

One important distinction: I deleted only `OptGuideOnDeviceModel`, not Chrome's entire `User Data` directory. Deleting the latter could wipe important browser information, including profiles, bookmarks, cookies and other data.

## How to check if Chrome is storing similar data on your laptop

If you're also running low on storage, you can check whether this directory exists on your Windows machine.

Open PowerShell and run:

```powershell
$path = "$env:LOCALAPPDATA\Google\Chrome\User Data\OptGuideOnDeviceModel"

Get-ChildItem $path -File -Recurse -Force -ErrorAction SilentlyContinue |
    Measure-Object Length -Sum
```

To get the result directly in GB:

```powershell
$path = "$env:LOCALAPPDATA\Google\Chrome\User Data\OptGuideOnDeviceModel"

$bytes = (Get-ChildItem $path -File -Recurse -Force -ErrorAction SilentlyContinue |
    Measure-Object Length -Sum).Sum

[math]::Round($bytes / 1GB, 3)
```

If the directory exists, these commands will help you measure its contents.

If you decide to remove it, close Chrome completely first. Also, keep in mind that Chrome may recreate or download model data again depending on the features and configuration in use.

Don't delete the entire Chrome user-data directory.

## Final thoughts

On-device AI models can enable useful features without requiring every operation to run in the cloud. But there's another side to this: **these features need local storage, and that storage consumption should be visible and understandable to users.**

In my case, nearly 8 GB was sitting inside a browser directory that I wouldn't normally think to inspect when troubleshooting a full C: drive.

I still haven't established exactly which Chrome feature triggered these downloads or whether they will return. But one thing is certain: checking the actual files on your system can sometimes reveal storage consumers that Windows' usual storage breakdown doesn't make obvious.

**Have you checked how much space Chrome is using on your machine?**
