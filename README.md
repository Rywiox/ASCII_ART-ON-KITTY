# eye-ascii

![Preview of the ASCII eye](docs/preview.gif)

**[Live demo](https://YOUR_USERNAME.github.io/eye-ascii/)** (the original HTML page, in your browser)

An animated, interactive ASCII art eye, right inside your Kitty terminal. It starts closed, slowly
opens, lazily follows your mouse cursor and blinks at random intervals.

## Requirements

| Need | Why |
| --- | --- |
| Arch Linux | Supported system |
| [Kitty](https://sw.kovidgoyal.net/kitty/) | Displays the images and reports the mouse |
| Python 3 | Runs the `eye` launcher (no extra modules) |
| Chromium | Runs the page in the background, without a window |
| DejaVu fonts | Draws the ASCII characters |
| Git or a web browser | Only to download the project |

Install the required packages:

```bash
sudo pacman -S --needed python chromium kitty ttf-dejavu
```

## Installation

Choose **one** method.

### 1. With Git (recommended)

The repository must be **public**. A public GitHub repository does not require a username or password. The command below disables Git's credential prompt; if the clone fails, check that `YOUR_USERNAME` has been replaced with the real GitHub username and that the repository is public.

```bash
GIT_TERMINAL_PROMPT=0 git clone https://github.com/YOUR_USERNAME/eye-ascii.git
cd eye-ascii
bash install.sh
```

### 2. From the official GitHub TAR.GZ archive

Open the project's GitHub page, click **Code > Download ZIP** only if you specifically need a ZIP.
For the TAR.GZ archive, click **Code > Download TAR.GZ** (or download the official archive from):

```text
https://github.com/YOUR_USERNAME/eye-ascii/archive/refs/heads/main.tar.gz
```

If your browser saved the file as `eye-ascii-main.tar.gz`, open a terminal in its download folder and run:

```bash
tar -xzf eye-ascii-main.tar.gz
cd eye-ascii-main
bash install.sh
```

`tar` is already available on a standard Arch Linux installation; you do not need `unzip`.

### 3. As a pacman package

```bash
sudo pacman -S --needed base-devel git
GIT_TERMINAL_PROMPT=0 git clone https://github.com/YOUR_USERNAME/eye-ascii.git
cd eye-ascii
makepkg -si
```

> `yay -S eye-ascii-git` does not work yet: the package is not published on the AUR.

The `install.sh` script installs any missing dependencies, copies `eye` to `/usr/local/bin` and the page to
`/usr/local/share/eye-ascii`.

## Usage

Open Kitty, then run:

```bash
eye
```

`sudo eye` also works. Root is not required: under `sudo`, privileges are dropped before Chromium
starts. Press `q`, `Esc` or `Ctrl+C` to quit.

Smaller images, for slower machines:

```bash
EYE_MAXW=800 eye
```

## Uninstall

Installed with `install.sh`:

```bash
sudo bash uninstall.sh
```

Installed with `makepkg`:

```bash
sudo pacman -R eye-ascii-git
```

## Troubleshooting

| Problem | Fix |
| --- | --- |
| “ce programme nécessite le terminal Kitty” | Run the command inside a Kitty window |
| “installez le paquet chromium” | `sudo pacman -S chromium` |
| `/usr/bin/eye existe déjà` | Remove the package first: `sudo pacman -R eye-ascii-git` |
| Slow or sluggish eye | `EYE_MAXW=800 eye` |

## Windows (WSL, untested)

In an administrator PowerShell, run `wsl --install archlinux`. Inside Arch, install the
requirements, follow method 1, start `kitty`, then run `eye` in the Kitty window.

## How it works

`oeil.html` runs in a headless Chromium instance. The `eye` launcher streams each frame to the
terminal with the Kitty graphics protocol and sends mouse movements back to the page. Nothing is
pre-recorded.

## Limitations

- Kitty only. tmux and SSH are not supported.
- The terminal displays images of the page's canvas, not text characters.
- Below 20 frames per second, eye movements look slowed down.
- The mouse is only tracked while it is over the Kitty window.

<img width="640" height="360" alt="preview" src="https://github.com/user-attachments/assets/8eeb815e-ca98-4d21-ae62-8098c4eebbc1" />
