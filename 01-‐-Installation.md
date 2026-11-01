# Dependencies

*Hello Contest* uses the VFO mode of Hamlib. For this to work properly, you either need to start `rigctld` using the `--vfo` flag, or install Hamlib version 4.6 or later.

# AppImage

1. Download the AppImage file from the [latest release](https://github.com/ftl/hellocontest/releases/latest/).
2. Make the AppImage file executable.
3. Start Hello Contest by launching the AppImage file.

```bash
VERSION=$(curl -sI https://github.com/ftl/hellocontest/releases/latest | grep -i location | grep -oP 'v\K[0-9a-zA-Z.-]+')
wget https://github.com/ftl/hellocontest/releases/latest/download/v${VERSION}/hellocontest_${VERSION}-x86_64.AppImage
chmod a+x hellocontest-${VERSION}-x86_64.AppImage
hellocontest-${VERSION}-x86_64.AppImage version
```

On Ubuntu starting from version 22.04 you need to install libfuse2 in order to run AppImages: `sudo apt-get install libfuse2`

For more information about AppImage see [appimage.org](https://appimage.org).

# Debian

1. Download the Debian package from [latest release](https://github.com/ftl/hellocontest/releases/latest/).
2. Install the package unsing apt-get
3. Start hellocontest in the terminal.

```bash
VERSION=$(curl -sI https://github.com/ftl/hellocontest/releases/latest | grep -i location | grep -oP 'v\K[0-9a-zA-Z.-]+')
wget https://github.com/ftl/hellocontest/releases/latest/download/v${VERSION}/hellocontest_${VERSION}_amd64.deb
sudo dpkg -i hellocontest_${VERSION}_amd64.deb
hellocontest
```

# Arch User Repository (AUR)

1. Clone the AUR package [hellocontest](https://aur.archlinux.org/packages/hellocontest): `git clone https://aur.archlinux.org/packages/hellocontest`
2. Install the package using makepkg: `makepkg -i hellocontest`
3. Start Hello Contest, either in the terminal (simply type `hellocontest`) or by using the application launcher of your choice.

# Build From Source

1. Clone the [Github repository](https://github.com/ftl/hellocontest): `git clone https://github.com/ftl/hellocontest.git`
2. Enter the project directory: `cd hellocontest`
3. Build the source code: `make`
4. Install Hello Contest: `sudo make install update_icons`
5. Start Hello Contest, either in the terminal (simply type `hellocontest`) or by using the application launcher of your choice.



