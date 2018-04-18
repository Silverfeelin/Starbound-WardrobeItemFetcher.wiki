# Installation

* Download the release of your choosing from the [Releases](https://github.com/Silverfeelin/Starbound-WardrobeItemFetcher/releases) page.
  * Need help choosing a download? See [Choosing a Release](#choosing-a-release).
* Unpack the downloaded archive to any desired location.
  * When updating, it is recommended (but not necessary) to first remove previous files.

# Choosing a Release

Releases have different archives attached, and it's up to you to choose one that'll work on your system.  
There's two types of releases:

## Framework-dependent

This type of release works on any operating system supported by the [.NET Core Runtime](https://www.microsoft.com/net/download/Windows/run). You'll have to install the [.NET Core Runtime](https://www.microsoft.com/net/download/Windows/run) separately.

This release is relatively small as it only contains code used by the application.

Example release name: `WardrobeItemFetcher-v1.0.0.zip`

## Self-contained

This type of release has no dependencies, as every file necessary is included with the application. The releases are bigger, but there's no need to install the .NET Core Runtime separately.

As self-contained applications have to be built individually, releases are generally built for the below platforms.

* Windows 10 (x64)
  * Example: `WardrobeItemFetcher-win10-v1.0.0.zip`
* macOS Sierra (x64)
  * Example: `WardrobeItemFetcher-osx.10.12-v1.0.0.zip`
* Ubuntu 16.04 (x64)
  * Example: `WardrobeItemFetcher-ubuntu.16.04-v1.0.0.zip`