# I turned a broken-screen Galaxy S20+ into a personal AI server

My Galaxy S20+ 5G (SM-G986N, Korean model, Snapdragon 865) had a broken screen. It now boots Linux instead of Android and runs a local LLM (Gemma 4 E4B, Q4_K_M) with llama.cpp. The model runs on the phone itself, not in the cloud, and I can chat with it from my own devices over Tailscale.

I am not a developer. I built this with help from an AI assistant (Claude), which also helped write this post.

## What works
| Item | Result |
|---|---|
| Linux boot, Wi-Fi, remote access | Works |
| Gemma 4 E4B on CPU, 4 threads | About 28 tokens/s prompt processing, 7 tokens/s generation |
| My own 21-question public-service Q&A test | 21/21 passed, 51.5 s per answer on average |
| GPU (Mesa Turnip, Vulkan) | Runs, but about 4x slower on prompts and 13x slower on generation than the CPU, so I don't use it |
| 24-hour stability test | **Passed**: one question every 10 minutes, 144 of 144 answered, no shutdowns, 39.8 °C peak |
| Remote reboot (tested once) | Wi-Fi, the chat page and the model came back on their own in **68 seconds** |

The Q&A test checks for required keywords. It does not mean every answer is correct.

## How it works
1. **Stock Samsung kernel (4.19) with a custom initramfs.** I did not port a mainline kernel, so most hardware support was already there.
2. **An automatic way back.** The test system could reboot itself into Download mode, so a Linux PC could restore the stock boot image over USB.
3. **USB signals instead of a screen.** A dedicated USB ID, then a DHCP lease, then ping showed how far each boot got.
4. **Small scripts instead of reflashing.** Sending a script to the running phone cut a test from tens of minutes to about one minute.

I did press buttons to unlock the bootloader and during some early recovery attempts. After that, flashing and testing Linux was done remotely from the PC.

## What does not work yet
- I have not tested automatic recovery with the router off or after a sudden power loss.
- Android no longer runs, but its files are still in storage, and my Linux images sit inside its data partition.
- I have not tested a fallback boot image for when Linux fails to start.
- The old 4.19 kernel makes new features and security fixes hard to get.

## Before you try this
- It **erases all data** on the phone.
- It **permanently** trips the Knox warranty bit. Features such as Samsung Pay may stop working.
- It can break the phone. Use a spare device.
- I do not share Samsung firmware or boot images. You need to extract them from firmware for your own phone.

## Related projects
I am not the first to run Linux on this phone or its relatives, or to use one as an AI server:

- [linux-y2q](https://github.com/EdwinHu-OvO/linux-y2q): mainline kernel work for the same Snapdragon S20+, including touch, audio and a GNOME desktop on openSUSE. I use the stock Samsung kernel and run the phone as a server without a screen.
- [sm-g986n-edge-homelab](https://github.com/Nice-Major/sm-g986n-edge-homelab): the same Korean S20+ as an AI server. It runs Linux chroots on top of a running Android system, while my phone boots Linux without starting Android.
- [sd865-llm-lab](https://github.com/lota09/sd865-llm-lab): detailed LLM measurements on Snapdragon 865 phones, including Gemma 4 E4B on a Galaxy Note20 with mainline Linux, at a similar generation speed to mine.
- [r8q-arch](https://github.com/sitsirK/r8q-arch): mainline Linux and Arch Linux ARM on the S20 FE.
- [llama.cpp-s10](https://github.com/tannerbruhn/llama.cpp-s10): a Galaxy S10 as a local LLM server.
- [S20-Plus-Linux](https://github.com/internatofthings-coded/S20-Plus-Linux): the Exynos S20+.

This list is from a search on December 17, 2026. If I missed a similar project, please tell me.
