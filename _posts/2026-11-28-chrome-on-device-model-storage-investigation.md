---
layout: post
title: "The 8 GB Chrome Download I Didn't Know Was on My Laptop"
date: 2026-11-28 10:50:00 +0530
categories: [investigation, storage]
tags: [windows, chrome, storage, optimization]
---

*A Windows 11 storage investigation that led me to Chrome's on-device
model directory.*

> **Scope and accuracy note:** This post documents one machine and one
> investigation. I found a Chrome directory named
> `OptGuideOnDeviceModel` occupying about 7.96 GB. After removing that
> directory, reported free space increased by about 7.67 GB. This
> establishes what was present on my laptop and what happened after
> deletion; it does **not**, by itself, establish that Chrome violated a
> consent requirement, that every file was an AI model, or that the same
> storage footprint exists on other systems.

## The problem

My Windows 11 C: drive was filling up, even though the two games I had
installed were on a different drive. I couldn't remember installing
anything substantial that would explain the growing usage.

Windows Settings showed this initial storage breakdown:

  Category              Reported size
  ------------------- ---------------
  Installed apps              85.9 GB
  System & reserved           66.5 GB
  Other                       7.15 GB
  Temporary files             5.09 GB

The first suspicious category was **System & reserved**. Its expanded
view showed:

  Component            Reported size
  ------------------ ---------------
  System files               41.8 GB
  Reserved storage            6.5 GB
  Virtual memory               12 GB
  Hibernation file           6.17 GB

Rather than deleting files blindly, I started checking the likely
contributors.

## Ruling out some Windows storage

### 1. Shadow Copy storage

I ran this from an elevated terminal:

``` powershell
vssadmin list shadowstorage
```

The result showed:

-   Used Shadow Copy Storage: **0 bytes**
-   Allocated Shadow Copy Storage: **0 bytes**
-   Maximum Shadow Copy Storage: **3.66 GB**

So System Restore shadow copies were not consuming the space at that
point.

### 2. Windows component store

Next, I analyzed the Windows component store:

``` powershell
DISM /Online /Cleanup-Image /AnalyzeComponentStore
```

The output reported:

  Component-store metric                 Size
  ------------------------------- -----------
  Explorer-reported size             20.82 GB
  Actual size                        19.48 GB
  Shared with Windows                 8.13 GB
  Backups and disabled features      10.97 GB
  Cache and temporary data          379.91 MB

DISM also reported **6 reclaimable packages** and recommended
component-store cleanup.

My first cleanup attempt failed with:

``` text
Error: 0x800f0806
The operation could not be completed due to pending operations.
```

I restarted Windows to allow pending servicing operations to complete,
then retried:

``` powershell
DISM /Online /Cleanup-Image /StartComponentCleanup
```

This time it completed successfully. I did not record the free-space
figure immediately before and after this cleanup, so I cannot attribute
a precise amount of recovered space to DISM.

## Finding where the space actually lived

I then measured the largest top-level directories on C:. The PowerShell
scan reported:

  Directory                    Measured size
  -------------------------- ---------------
  `C:\Users`                        53.38 GB
  `C:\Windows`                      39.34 GB
  `C:\Program Files`                35.13 GB
  `C:\ProgramData`                  11.74 GB
  `C:\Program Files (x86)`           5.77 GB

The user profile was the biggest of these measured directories.

Inside `C:\Users\envy`, the breakdown was:

  Directory       Measured size
  ------------- ---------------
  `AppData`            46.64 GB
  `.ollama`             2.92 GB
  `Music`               1.06 GB
  `Videos`              1.05 GB
  `.vscode`             0.86 GB
  `Downloads`           0.42 GB

`AppData` was the clear lead. Its contents were:

  Directory      Measured size
  ------------ ---------------
  `Local`             41.70 GB
  `Roaming`            4.66 GB
  `NPU`                0.18 GB
  `LocalLow`           0.12 GB

Inside `AppData\Local`, the largest directories were:

  Directory           Measured size
  ----------------- ---------------
  `Google`                 14.38 GB
  `Microsoft`               7.67 GB
  `Programs`                6.13 GB
  `Temp`                    3.22 GB
  `pip`                     2.62 GB
  `BraveSoftware`           1.34 GB
  `Packages`                1.28 GB
  `MathWorks`               0.96 GB
  `ms-playwright`           0.88 GB
  `npm-cache`               0.87 GB

Google Chrome accounted for nearly all of the Google directory: **14.31
GB**.

## The unexpected directory: `OptGuideOnDeviceModel`

Chrome's `User Data` directory was also 14.31 GB. A scan of its largest
individual files showed paths under several areas, including browser
caches, extension data, service-worker storage, and this directory:

``` text
C:\Users\envy\AppData\Local\Google\Chrome\User Data\OptGuideOnDeviceModel
```

I measured the main candidate directories rather than assuming the
largest-looking path was responsible.

  Chrome data directory                     Measured size
  --------------------------------------- ---------------
  `OptGuideOnDeviceModel`                    **7.956 GB**
  `Default\Service Worker\CacheStorage`          1.055 GB
  `Default\Cache`                                0.268 GB
  `Profile 1\Cache`                              0.234 GB
  `Profile 2\Cache`                              0.274 GB
  `Profile 3\Cache`                              0.302 GB
  `Profile 5\Cache`                              0.139 GB
  `Default\Code Cache`                           0.282 GB

The directory name strongly suggested that it held data for an on-device
model feature. The investigation established its name, location, and
size. I did not independently inspect the model files or establish
exactly which Chrome feature downloaded each version.

The directory contained versioned subdirectories and files such as:

``` text
OptGuideOnDeviceModel\
  2025.8.8.1141\
    weights.bin
  2025.8.21.1028\
    weights.bin
    cache.bin
```

The presence of `weights.bin` files and the directory name are
consistent with downloaded model data. They are not, on their own, proof
of the model's precise purpose or of a consent violation.

## Removing the directory and measuring the result

After completely closing Chrome, I removed only the
`OptGuideOnDeviceModel` directory:

``` powershell
Remove-Item "$env:LOCALAPPDATA\Google\Chrome\User Data\OptGuideOnDeviceModel" -Recurse -Force
```

I then checked the C: drive with:

``` powershell
Get-PSDrive C
```

The recorded figures were:

  C: drive     Before removal   After removal
  ---------- ---------------- ---------------
  Used              161.16 GB       153.49 GB
  Free               21.07 GB        28.74 GB

That is an increase of **7.67 GB in reported free space**.

The directory scan had measured 7.956 GB, while the before/after drive
figures show a 7.67 GB increase. These measurements are not identical;
filesystem accounting, rounding, and other background activity can
affect the observed difference. The safe statement is that the deletion
was followed by approximately 7.67 GB more free space.

I did **not** delete Chrome's `User Data` directory or browser profiles.
Those contain important information such as browsing profiles,
passwords, bookmarks, cookies, and site data. I also had not yet
completed the separate cache cleanup when documenting this result.

## What this investigation does---and does not---show

### What I observed

-   Windows 11 reported that my C: drive was running low.
-   My two games were installed on another drive.
-   A directory named `OptGuideOnDeviceModel` existed inside Chrome's
    user-data directory.
-   That directory measured approximately **7.96 GB**.
-   It contained versioned directories with files named `weights.bin`
    and `cache.bin`.
-   After I removed that directory, the reported free space increased by
    approximately **7.67 GB**.

### What I have not established

-   Whether Chrome downloaded the files automatically, and under exactly
    what conditions.
-   Which specific Chrome feature or experiment was responsible for each
    file.
-   Whether the download was covered by a setting, notice, or consent
    flow that I had previously accepted.
-   Whether Chrome will recreate or download the files again.
-   Whether other Chrome installations or Windows machines have the same
    storage footprint.

I was not aware of these files and had not knowingly chosen to download
a nearly 8 GB model bundle. That is an important user-experience
concern, but it is different from proving that no consent was obtained
or that a policy was violated.

## How to investigate this on your own Windows machine

The following commands are useful for measuring the same location. Run
PowerShell as your normal user; administrator access is not required for
the Chrome user-data directory.

Measure the directory:

``` powershell
$path = "$env:LOCALAPPDATA\Google\Chrome\User Data\OptGuideOnDeviceModel"

Get-ChildItem $path -File -Recurse -Force -ErrorAction SilentlyContinue |
    Measure-Object Length -Sum
```

For a human-readable size in GB:

``` powershell
$path = "$env:LOCALAPPDATA\Google\Chrome\User Data\OptGuideOnDeviceModel"

$bytes = (Get-ChildItem $path -File -Recurse -Force -ErrorAction SilentlyContinue |
    Measure-Object Length -Sum).Sum

[math]::Round($bytes / 1GB, 3)
```

If you decide to remove it, first close Chrome completely. Understand
that Chrome may recreate or redownload model data later. Do not delete
the entire `User Data` directory as a shortcut.

## The larger point

A storage investigation should identify the files responsible before
recommending cleanup. In this case, a directory buried several levels
inside a browser profile accounted for nearly 8 GB---space that Windows'
broad storage categories did not make obvious.

The useful question is not simply whether on-device models are good or
bad. They can enable useful local features, but large downloads should
be discoverable, their purpose should be understandable, and users
should have clear control over storage and downloads.

**My takeaway:** software can consume meaningful disk space outside the
obvious application-installation directory. When a drive fills
unexpectedly, inspect actual directory sizes and verify the effect of
any cleanup instead of relying on assumptions.
