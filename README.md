# Vanstack Lounges

A social communication platform built around customization and the community. Connect with your friends, create your own lounges, and communicate with text, voice, video, and even screen sharing.

Customizable themes, plugin support, flexible window layouts, an extensive list of personalization options, VanStack Lounges gives you control over how you can interact and communicate with your communities.

Designed with gamers, developers, and everday users in mind, bringing together a fast and adaptable experience.

## System Requirements

### Windows (x64, ARM64)

| | Minimum | Recommended | Source |
|---|---|---|---|
| OS | Windows 10 64-bit (x64); Windows 11 on ARM64 | Windows 11 | C |
| CPU | x86-64 with SSE3; any ARM64 that runs Windows 11 | 4+ cores from about 2018 or later, for 1080p screen sharing | C / E |
| RAM | 4 GB | 8 GB | E (app uses about 0.5 GB idle, see below) |
| Disk | 600 MB free (installed size 580 MB, of which 161 MB is FFmpeg) | 1 GB (cache and logs) | M / E |
| GPU | Not required: software rendering is bundled (SwiftShader) | GPU with DirectX 11/12 | P / E |
| Network | 0.2 Mbps up and down for voice | 10 Mbps up for 1080p60 screen sharing | P / E |

### Linux (x86_64, ARM64: .deb, .rpm, AppImage, Flatpak, tar.gz)

| | Minimum | Recommended | Source |
|---|---|---|---|
| Distribution | glibc 2.34 or newer, GTK 4 (e.g. Ubuntu 22.04, Debian 12, Fedora 36, RHEL 9). The .deb asks for libc6 >= 2.39 (Ubuntu 24.04, Debian 13) | Ubuntu 24.04+, Debian 13+, Fedora 41+ | M (objdump) / P. Minimum GTK 4 version not checked; launch on 22.04 not tested |
| CPU | x86-64 with SSE3, or ARM64 | 4+ cores from about 2018 or later | C / E |
| RAM | 4 GB | 8 GB | E |
| Disk | deb/rpm/tar 370 MB; AppImage 189 MB; Flatpak 370 MB plus the GNOME 51 runtime (about 1.1 GB, shared) | 1 GB | M |
| Display | X11 or Wayland | Wayland with PipeWire and xdg-desktop-portal for screen sharing | P |
| Audio | PulseAudio or PipeWire | PipeWire | P |
| Network | as Windows | as Windows | P / E |
