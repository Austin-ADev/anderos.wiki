# Welcome to the AnderOS wiki!

This wiki contains the docs for AnderOS,
including its graphics library, UI framework,
desktop environment, kernel, and APIs, ect, ect.

## Documentation Guide:

- [Getting Started](#getting-started-with-anderos)
- [AndGDI](AndGDI)
- [AnderX](AnderX)
- [Themes](Themes)
- [Desktop Environment](Desktop-Environment)
- [Kernel](Kernel)

## Getting Started With AnderOS:

## Build and run (Using GRUB and QEMU):

### Clone repo:
```bash
git clone https://github.com/Austin-ADev/anderos.git
cd anderos
```
### Setup on Linux:

1. Install QEMU, GRUB, and NASM:
```bash
# Debian/Ubuntu
sudo apt install nasm gcc-multilib grub-pc-bin xorriso qemu-system-i386   
# Fedora
sudo dnf install nasm gcc glibc-devel.i686 libgcc.i686 grub2-tools xorriso qemu-system-x86
# Arch
sudo pacman -S nasm gcc lib32-gcc-libs grub xorriso qemu   
```
2. Build and Run:
```bash
./build.sh && ./run.sh
```

### Setup on Windows

#### Option A: WSL2 (recommended)
```powershell
wsl --install -d Ubuntu
```
Then follow the Linux instructions [above](#setup-on-linux)

#### Option B: Native (MSYS2)
1. Install MSYS2 from https://www.msys2.org/
2. In MINGW32 shell:
```bash
pacman -S mingw-w64-i686-gcc mingw-w64-i686-binutils nasm xorriso grub
```
3. Install QEMU:
```bash
winget install qemu.qemu
```
4. Build & run:
```bash
./build.sh && ./run.sh
```

It should then boot, and you should be able to see the DE!