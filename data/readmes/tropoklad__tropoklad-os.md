# Tropoklad OS: Arch Linux with a repair assistant and one-command undo

> ### [Читать по-русски → README.ru.md](README.ru.md)
> Полное описание системы и Tropo.exe на русском.

**Tropoklad OS is a free Linux distribution based on Arch Linux with a built-in assistant, Tropo, that repairs the system and installs software from plain-language requests and takes a snapshot before it repairs, installs or updates, so the change can be undone.** Common faults are found by ordinary code, without an AI model. A model is optional and can run on your own computer.

The name comes from the Russian word тропоклад, built from *тропа* (trail) and *прокладывать* (to lay a path): someone who makes a path where there was none.

**Before you try it:** this is version 0.1, tested only in a virtual machine. The installer erases the whole disk. Secure Boot has to be off. The interface and the assistant currently speak Russian.

![Tropoklad OS desktop: KDE Plasma in dark green, with Tropo at a small monitor in the lower right corner, confirming a reminder](docs/img/desktop.jpg)

| | Tropoklad OS 0.1 |
|---|---|
| Base | Arch Linux from the official repositories, plus our own packages: `tropoklad` and a speech model |
| Desktop | KDE Plasma, optional |
| License | MIT |
| Status | 0.1, early. Tested only in a virtual machine |
| Processor | x86-64 |
| RAM | 4 GB minimum, 16 GB comfortable |
| Disk | 25 GB minimum, 60 GB or more comfortable. Erased completely |
| Languages | Russian: installer, interface, assistant, voice input |
| AI models | none required. Local: `qwen3.5:0.8b` to `qwen3.8:27b` through Ollama. Cloud: any OpenAI-compatible service, or Codex, with your own key |
| Offline | fault detection, service repairs, undo, voice input and an already downloaded local model work without internet. Installation, new packages and updates need it |

There is also a separate program for Windows 10 and 11, a single file called `Tropo.exe`. It is [described below](#tropo-for-windows-10-and-11).

## What can you ask Tropo to do?

Write in the Tropo window or after `tropo do` in a terminal. Requests are in Russian, so here is what to type and what it means.

| Type this | Meaning | What happens |
|---|---|---|
| `пропал звук` | the sound is gone | checks sound services and volume, offers a repair |
| `принтер не печатает` | the printer does not print | finds a disabled or failed print service |
| `нет интернета` | no internet | checks NetworkManager, the route and automatic connection |
| `поставь vlc` | install vlc | finds the package, asks, installs, checks the result |
| `поставь программу для монтажа` | install a video editor | shows up to five programs to choose from |
| `хочу играть` | I want to play games | after one approval updates the system, then installs Steam and 32-bit drivers |
| `отмени` | undo | names the last change, asks, puts it back |

None of this needs an AI model or a key. For a fault Tropo does not recognise, it needs one.

One English command already works in the window and in the terminal: `install vlc`, with any program name. Any other English request goes to the AI model, if you have connected one, and the model is told to answer in Russian. We have not tested that route.

| | |
|---|---|
| ![Tropo window with a trail of past changes: print service enabled, vlc installed, sound turned on, and a button to undo a step](docs/img/tropo.jpg) | ![Tropo at work: a calculator is open on its own small monitor, with a green cursor and the word "done"](docs/img/ruki.jpg) |
| The Tropo window keeps the whole history. "Отменить этот шаг" means "undo this step" | Tropo tests programs on its own small screen, without network access or your files. With an AI key, the text and pictures of that screen go to the AI service |

## How do you undo a change?

```
sudo tropo undo         undo the last change, no reboot
sudo tropo undo 12      undo change number 12
sudo tropo rollback     return the whole system to a snapshot, then reboot
```

Tropo compares the system before and after each change: failed services, network, DNS, package dependencies, free space. If something got worse, it puts the files back by itself. If the system does not boot, pick **Tropoklad OS snapshots** in the boot menu, enter a snapshot from before the problem and run `sudo tropo rollback` with its number.

Undo has limits. Home folders, AI models and logs are not part of the snapshots, so a rollback neither restores nor damages them. A cleaned package cache does not come back. `tropo get` installs a project with plain `pacman`, and `tropo undo` does not cover it. Snapshots live on the same disk, so keep a separate backup of important files.

## Is it safe to let an AI agent repair Linux?

AI models make mistakes, so the local model has no shell of its own. It picks an action from a [short list](src/tropo/actions.py), and code checks it. One item on the list is a shell command: the model can only propose it, you see the full text and decide.

- **On its own,** if you allowed it during installation, Tropo may restart a service, bring a config file back from a snapshot, install or reinstall an Arch package, and clean the package cache. Once a day it may also add one improvement from a [set reviewed by people](src/share/tweaks). That can install a package, turn on its service or write its settings, for example a size limit for system logs, and you can undo it. Daily system updates stay off unless you turn them on.
- **After you say yes** it does what the model or the fault check proposes beyond that: removes packages, turns other services on or off, writes other config files, updates the system or runs a shell command.
- **Closed to its file actions:** passwords and user accounts, the login screen, sudo, PAM, SSH and other keys, saved network connections, `fstab`, the GRUB boot menu, mkinitcpio and Tropo's own limits. Tropo writes only where ordinary settings live: sound, network, Bluetooth, sleep and power, clock, journal, memory, kernel, language, mirror list. It can read the rest of `/etc` and bring it back from a snapshot, but not write there. A mistake in the kernel settings can affect booting. A shell command is not checked against this list, so read it before you agree.

With `sudo tropo mode ask` Tropo suggests repairs and improvements and waits for your yes. It still puts back a change that was interrupted.

**One door is open without a password.** The desktop character uses it to install and remove programs: it asks yes or no and takes a snapshot. The door itself does not see that question, so any program running under the computer owner's account can call it. That is why the list behind it is short: installing or removing a desktop program from the Arch repositories, restarting a known or failed service, and undoing the character's own last change. It is closed to guest accounts and to the network. [One command](docs/HOW.md#поговорить-с-малышом) (the page is in Russian) makes it ask for a password too.

Codex works differently. With your key it gets a command line with administrator rights. Home folders, disks in `/mnt`, `/media` and `/run/media`, Tropo's keys, saved Wi-Fi passwords and snapshots are hidden from it. This protects against mistakes and is not a wall: commands it runs in your desktop session, for example to change the theme, can reach your files, and it can see the system's password hashes. One command undoes its changes to system files and to the look of the desktop, but not to other files in your home folder or on other disks.

More detail: [how it works](docs/en/HOW.md).

## Which local AI model will it use?

None, until you agree to download it. Tropo picks the strongest model in its table that fits your memory and tells you the size first.

| Your computer | Model in Ollama | Download |
|---|---|---|
| 4 GB of RAM | `qwen3.5:0.8b`, only answers, may not change the system | 1.3 GB |
| 8 GB of RAM | `qwen3.5:2b` | 2.7 GB |
| 12 GB of RAM or a graphics card with 5 GB | `qwen3.5:4b` | 3.3 GB |
| graphics card with 8 GB | `qwen3.5:9b` | 6.6 GB |
| graphics card with 24 GB | `qwen3.8:27b` | 17.7 GB |

The rules are in [models.toml](src/share/models.toml). You can also store keys for cloud services with `tropo keys add`. When one runs out, the same conversation continues on the next. Such a service sees your request and the logs and config files the agent reads.

## What else is inside

- **Voice input.** Hold Win+H, speak Russian, release. Speech is recognised on the computer, and the recording is not sent anywhere. The recognised text is then handled like a typed request.
- **Background jobs.** `tropo crew "поставь vlc"` hands over a task, and `--night` postpones it until night.
- **Moving from Windows.** Tropo copies your folders, browser bookmarks and Thunderbird mail if Windows is on another disk. The disk you install to is erased, so copy your files first. [What is not copied](docs/en/FAQ.md#can-i-install-it-next-to-windows).
- **Problem report.** `tropo report` writes one text file and removes the names, addresses, network names and keys it recognises. It is not sent anywhere. Read it before you send it to someone.

Everything except our own packages comes from the official Arch repositories and is updated with the usual `sudo pacman -Syu`. The `tropoklad` package does not update itself yet: new versions are on the [Releases](../../releases) page. The full list of what we wrote, with links to the code, is in [docs/SVOYO.md](docs/SVOYO.md) (in Russian).

## Tropo for Windows 10 and 11

`Tropo.exe` is one file with nothing to install. You describe a problem, it looks, suggests one step and waits for a yes. "Undo" reverts the last step in Windows itself, except for deleted temporary files. `позови малыша` ("call the character") puts Tropo in the corner of the screen. With your permission a third-party AI model helps it through our server, and you need no key: it talks, writes documents, tables, web pages and programs, and works with the mouse. There is a free daily limit. It speaks Russian and has not been tested on a Windows in another language.

Download: [release tropo-windows-0.3.0](../../releases/tag/tropo-windows-0.3.0). How to verify the file, what it can and cannot do: [Tropo for Windows](windows/terminal/README.en.md).

## What has been tested, and what has not

Tested in a virtual machine: installation from scratch, repair, undo, rollback from the boot menu, background jobs, service keys, copying files from a Windows disk.

Not ready:

- **Real computers and laptops.** Wi-Fi, sleep, battery and graphics cards have not been tested.
- **Repair by the local model.** It downloads and starts. With 4 GB of RAM it only answers questions. Repair with the larger models has not been tested yet.
- **Installation next to Windows, and disk encryption.** Not available.
- **Secure Boot.** Not supported, turn it off.
- **Finds.** A desktop list of free AI services, still in development. The public feed is not running yet.

Plans: [docs/PLAN.md](docs/PLAN.md) (in Russian).

## How to try it in a virtual machine

1. Take the latest `.iso` from [Releases](../../releases). If there is none, build it yourself as shown below.
2. Create a virtual machine: type Arch Linux (64-bit), 4 GB of RAM or more, 2 processors or more, a disk of at least 25 GB, network and sound on. We test on QEMU, which [virt-manager](https://virt-manager.org) uses. We have not tried [VirtualBox](https://www.virtualbox.org/wiki/Downloads) yet.
3. Boot the image and type `tropo-install`. The installer is in Russian. It asks for the disk, a user name, a password twice, a computer name, a time zone, whether to install KDE Plasma, and whether Tropo may repair things on its own. Answer the last two with `y` or `n`. Nothing is written until you type the disk name again to confirm. Then it downloads about 2 GB with the desktop. If the internet stays down for 10 minutes, run `tropo-install` again: it keeps what it has downloaded.

   **Wi-Fi in the 0.1.1 image.** The installer fails to join a network with a password and blames the password even when it is right. This was our bug, and 0.1.2 fixes it. If you have the 0.1.1 image, use a cable, or join the network before `tropo-install`: `iwctl --passphrase 'PASSWORD' station wlan0 connect 'NETWORK NAME'`. If your adapter is not `wlan0`, `iwctl station list` shows its name. The installer then sees the connection and copies it to the installed system.
4. Detach the image, reboot and log in. A welcome window opens. Without a desktop, type `tropo`.
5. Ask for something: type `install vlc` in the Tropo window, enter your password and press "Делай" ("do it").

A real computer is installed the same way from a USB stick. The disk is erased completely, together with Windows and every file on it. Your own AI assistant can prepare the stick: give it [docs/AGENT_INSTALL.md](docs/AGENT_INSTALL.md).

## Commands

```
tropo                      how the system is doing
tropo pc                   what this computer is and what will run on it
tropo do "поставь vlc"     say what to do
tropo chat                 a conversation, needs an AI model
tropo ask "..."            ask without changing anything, needs an AI model
tropo crew "..."           hand over a job; --night postpones it
tropo changes              what was changed and why
tropo report "..."         problem report; personal data it recognises is removed
sudo tropo undo            undo the last change
sudo tropo rollback        return the whole system to a snapshot, after a reboot
tropo tweaks               small optional improvements
tropo get                  install our other projects
tropo move                 copy files, bookmarks and mail from Windows on another disk
tropo keys                 keys for AI services
tropo gate on              let other programs on this computer use those keys
sudo tropo mode ask        suggest repairs, wait for your yes
```

Command names are English. Their output is Russian.

## Build the ISO yourself

On Arch Linux:

```
sudo pacman -S --needed archiso base-devel python
sudo iso/build.sh
```

On any other Linux with Docker:

```
docker run --rm --privileged -v "$PWD:/repo" archlinux/archlinux:latest bash -c \
  'pacman -Syu --noconfirm archiso base-devel python && /repo/iso/build.sh'
```

The image appears in the `out` folder.

## Documentation

- [How it works](docs/en/HOW.md): snapshots, the list of allowed actions, health checks, network use
- [FAQ](docs/en/FAQ.md)
- [Tropo for Windows](windows/terminal/README.en.md)
- In Russian: [full description](README.ru.md), [internals](docs/HOW.md), [changing the look and adding games](docs/MODS.md), [how to contribute](CONTRIBUTING.md)

The easiest contribution is a tweak: one file of about ten lines.

## License

[MIT](LICENSE). Use it, change it, share it, sell it, also in a closed project. Keep the license text and the copyright line. Arch packages and AI models have their own licenses.

Tropoklad OS is based on Arch Linux but is not affiliated with or endorsed by the Arch Linux project.
