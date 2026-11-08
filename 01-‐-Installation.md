# Dependencies

- Qt6
- Hamlib 4.6 (if using Hamlib to connect *Hello Contest* to your radio)

# AppImage

1. Download the AppImage file from the [latest release](https://github.com/ftl/hellocontest/releases/latest/).
2. Make the AppImage file executable.
3. Start *Hello Contest* by launching the AppImage file.

```bash
VERSION=$(curl -sI https://github.com/ftl/hellocontest/releases/latest | tr -d '\r' | sed -n 's|^location:.*/tag/v||p')
wget https://github.com/ftl/hellocontest/releases/download/v${VERSION}/hellocontest-${VERSION}-x86_64.AppImage
chmod a+x hellocontest-${VERSION}-x86_64.AppImage
./hellocontest-${VERSION}-x86_64.AppImage version
```

To update the AppImage without a complete download, use `AppImageUpdate (https://github.com/AppImageCommunity/AppImageUpdate)` or `AppImageLauncher`:

```bash
AppImageUpdate hellocontest-*-x86_64.AppImage
```

Versions before 1.5.0 need libfuse2 (sudo apt install libfuse2). From version 1.5.0 the AppImage uses a runtime that does not need libfuse2.

For more information about AppImage see https://appimage.org.

# Debian

1. Download the Debian package from [latest release](https://github.com/ftl/hellocontest/releases/latest/).
2. Install the package unsing apt-get
3. Start `hellocontest` in the terminal.

```bash
VERSION=$(curl -sI https://github.com/ftl/hellocontest/releases/latest | tr -d '\r' | sed -n 's|^location:.*/tag/v||p')
wget https://github.com/ftl/hellocontest/releases/download/v${VERSION}/hellocontest_${VERSION}_amd64.deb
sudo apt install hellocontest_${VERSION}_amd64.deb
hellocontest
```

# Arch User Repository (AUR)

1. Clone the AUR package [hellocontest](https://aur.archlinux.org/packages/hellocontest): `git clone https://aur.archlinux.org/hellocontest.git`
2. Enter the directory: `cd hellocontest`
3. Build and install the package using makepkg: `makepkg -i hellocontest`
4. Start *Hello Contest*, either in the terminal (simply type `hellocontest`) or by using the application launcher of your choice.

```bash
git clone https://aur.archlinux.org/hellocontest.git
cd hellocontest
makepkg -si
hellocontest
```

# Flatpak

1. Add the Flathub repository, it provides the runtime that the package needs.
2. Download the flatpak file from the latest release (https://github.com/ftl/hellocontest/releases/latest/).
3. Install the package and start Hello Contest.

```bash
latpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
VERSION=$(curl -sI https://github.com/ftl/hellocontest/releases/latest | tr -d '\r' | sed -n 's|^location:.*/tag/v||p')
wget https://github.com/ftl/hellocontest/releases/download/v${VERSION}/hellocontest-${VERSION}-x86_64.flatpak
flatpak install --user ./hellocontest-${VERSION}-x86_64.flatpak
flatpak run com.thecodingflow.hellocontest
```

The Flatpak package keeps its settings and its log files separately from the other packages, in `~/.var/app/com.thecodingflow.hellocontest/`. A package from a file does not update itself.

# Build From Source

You need Go 1.26 or later, a C++ compiler and the development packages of Qt 6. On Debian and Ubuntu:

```bash
sudo apt install build-essential qt6-base-dev qt6-base-private-dev qt6-svg-dev qt6-tools-dev
```

1. Clone the [Github repository](https://github.com/ftl/hellocontest): `git clone https://github.com/ftl/hellocontest.git`
2. Enter the project directory: `cd hellocontest`
3. Build the source code: `make`
4. Install Hello Contest: `sudo make install update_icons`
5. Start Hello Contest, either in the terminal (simply type `hellocontest`) or by using the application launcher of your choice.



