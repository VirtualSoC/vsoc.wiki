
vSoC can run on Linux, Windows, and (experimentally) macOS. The following instructions have been tested on Ubuntu 24.04 LTS, Windows 10/11, and macOS Ventura.

## Linux

The following instructions have been tested on Ubuntu 24.04 LTS; other distributions should work with the equivalent packages. vSoC uses KVM for hardware acceleration, so make sure virtualization is enabled in your BIOS/firmware and that `/dev/kvm` is accessible. GPU-accelerated rendering additionally requires a working OpenGL/EGL/Vulkan stack (e.g., the NVIDIA proprietary driver on hosts with an NVIDIA GPU).

1. Install the build dependencies:

```bash
sudo apt update
sudo apt install -y build-essential git unzip wget cmake ninja-build meson pkg-config \
    libpixman-1-dev libsdl2-dev libglib2.0-dev libcapstone-dev liblzo2-dev libxml2-dev \
    libjpeg-dev libpng-dev libepoxy-dev libdrm-dev libgl1-mesa-dev libegl1-mesa-dev libvulkan-dev \
    libavcodec-dev libavformat-dev libavutil-dev libswscale-dev libavfilter-dev libswresample-dev libavdevice-dev \
    libx11-dev libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev libwayland-dev libxkbcommon-dev wayland-protocols
```

Add your user to the `kvm` group so vSoC can use hardware acceleration (log out and back in for it to take effect):

```bash
sudo usermod -aG kvm $USER
```

2. Choose a working directory (referenced as `$BASE_DIR` below) and pull down the source code of vSoC along with its submodules:

```bash
export BASE_DIR=`pwd`
git clone https://github.com/VirtualSoC/vsoc.git -b vsoc
cd vsoc
git submodule update --init --recursive
cd ..
```

3. Build the external dependencies. Unlike Windows and macOS, we do not ship prebuilt Linux binaries for [`glfw`](https://github.com/glfw/glfw) and [`cimgui`](https://github.com/cimgui/cimgui), so build them from source and install them into `$BASE_DIR`. Use the exact versions below: vSoC links against cimgui built with Dear ImGui 1.89.5, and mainline GLFW 3.4 (which provides `glfwGetPlatform`, required by that cimgui).

```bash
mkdir -p $BASE_DIR/src $BASE_DIR/lib

# GLFW (mainline 3.4)
git clone -b 3.4 --depth 1 https://github.com/glfw/glfw.git $BASE_DIR/src/glfw
cmake -S $BASE_DIR/src/glfw -B $BASE_DIR/obj/glfw -G Ninja -DCMAKE_INSTALL_PREFIX="$BASE_DIR" -DBUILD_SHARED_LIBS=ON
ninja -C $BASE_DIR/obj/glfw install

# cimgui (pinned to the commit whose imgui submodule is v1.89.5)
git clone https://github.com/cimgui/cimgui.git $BASE_DIR/src/cimgui
cd $BASE_DIR/src/cimgui
git checkout 925d24572d3953d467b88c08f37405617f6acdf1
git submodule update --init --recursive
cd $BASE_DIR
cmake -S $BASE_DIR/src/cimgui/backend_test/example_glfw_opengl3/ -B $BASE_DIR/obj/cimgui -G Ninja -DCMAKE_INSTALL_PREFIX="$BASE_DIR"
ninja -C $BASE_DIR/obj/cimgui
cp $BASE_DIR/obj/cimgui/libcimgui.so $BASE_DIR/lib/
```

4. Configure and build the emulator. It typically takes ~15 minutes to complete, depending on the hardware.

```bash
export LIBRARY_PATH="$BASE_DIR/lib/"
export LD_LIBRARY_PATH="$BASE_DIR/lib/"
export PKG_CONFIG_PATH="$BASE_DIR/lib/pkgconfig/"

cd vsoc
./configure --extra-cflags="-I$BASE_DIR/include" --extra-ldflags="-L$BASE_DIR/lib" --prefix="$BASE_DIR" --bindir="$BASE_DIR/bin" --enable-kvm --disable-gtk --enable-sdl --target-list=x86_64-softmmu --disable-werror
make install -j$(nproc)
cd ..
```

5. When the build completes, extract the guest image. We haven't set up a separate Linux image package yet, so we extract the image from the Windows binary for now. You can choose either the Android image or the OpenHarmony image.

```bash
# Android image
wget https://github.com/VirtualSoC/vsoc/releases/download/beta-2408/vsoc_android_win_amd64.zip
unzip vsoc_android_win_amd64.zip img/*
```

```bash
# OpenHarmony image
wget https://github.com/VirtualSoC/vsoc/releases/download/beta-2408/vsoc_ohos_win_amd64.zip
unzip vsoc_ohos_win_amd64.zip img/*
```

6. Start vSoC with KVM acceleration. The `LD_LIBRARY_PATH` export lets `qemu-system-x86_64` find the `glfw`/`cimgui` libraries built in step 3.

```bash
# Android
export LD_LIBRARY_PATH="$BASE_DIR/lib/"
cd bin
./qemu-system-x86_64 -accel kvm -cpu host -m 8192 -smp 8 -machine usb=on -device usb-kbd -device usb-tablet -device intel-hda -device hda-duplex -netdev user,id=cell -device virtio-net-pci,netdev=cell -netdev user,id=wlan -device virtio-net-pci,netdev=wlan -kernel ../img/kernel -append "nokaslr no_timer_check console=ttyS0 RAMDISK=vdb DATA=vdc quiet" -initrd ../img/initrd.img -drive index=0,if=virtio,id=system,file=../img/system.img,format=raw -drive index=1,if=virtio,id=ramdisk,file=../img/ramdisk.img,format=raw -drive index=2,if=virtio,id=userdata,file=../img/userdata.qcow2,format=qcow2 -device teleport,display_width=3840,display_height=2160
```

```bash
# OpenHarmony
export LD_LIBRARY_PATH="$BASE_DIR/lib/"
cd bin
./qemu-system-x86_64 -accel kvm -cpu host -m 8192 -smp 8 -drive if=none,file=../img/updater.img,format=raw,id=updater,index=0 -device virtio-blk-pci,drive=updater -drive if=none,file=../img/system.img,format=raw,id=system,index=1 -device virtio-blk-pci,drive=system -drive if=none,file=../img/vendor.img,format=raw,id=vendor,index=2 -device virtio-blk-pci,drive=vendor -drive if=none,file=../img/userdata.img,format=raw,id=userdata,index=3 -device virtio-blk-pci,drive=userdata -kernel ../img/bzImage -initrd ../img/ramdisk.img -append "nokaslr earlycon=pl011,0x9000000 no_timer_check console=ttyS0,115200 init=/bin/init debug hardware=qemu default_boot_device=a003e00.virtio_mmio ohos.required_mount.system=/dev/block/vdb@/usr@ext4@ro,barrier=1@wait,required ohos.required_mount.vendor=/dev/block/vdc@/vendor@ext4@ro,barrier=1@wait,required ohos.required_mount.data=/dev/block/vdd@/data@ext4@nosuid,nodev,noatime,barrier=1,data=ordered,noauto_da_alloc@wait,reservedsize=104857600,required" -device intel-hda -device hda-duplex -netdev user,id=cell -device virtio-net-pci,netdev=cell -netdev user,id=wlan -device virtio-net-pci,netdev=wlan -device teleport,window_width=540,window_height=960,keep_window_scale=on,display_width=720,display_height=1280,phy_width=1080,phy_height=1920 -L pc-bios > ../log.txt 2>&1
```

## Windows

1. Download and install MSYS2 following the instructions at [https://www.msys2.org/](https://www.msys2.org/). Do **NOT** install MSYS2 in paths that contain spaces, e.g., C:/Program Files.

2. Open the MSYS2 MinGW x64 terminal (**NOT** MSYS2 MSYS terminal) and install dependencies using:

```bash
pacman -S base-devel git unzip wget mingw-w64-x86_64-binutils mingw-w64-x86_64-crt-git mingw-w64-x86_64-headers-git mingw-w64-x86_64-gcc-libs mingw-w64-x86_64-gcc mingw-w64-x86_64-gdb mingw-w64-x86_64-make mingw-w64-x86_64-tools-git mingw-w64-x86_64-pkg-config mingw-w64-x86_64-winpthreads-git mingw-w64-x86_64-libwinpthread-git mingw-w64-x86_64-winstorecompat-git mingw-w64-x86_64-libmangle-git mingw-w64-x86_64-pixman mingw-w64-x86_64-SDL2 mingw-w64-x86_64-glib2 mingw-w64-x86_64-capstone mingw-w64-x86_64-lzo2 mingw-w64-x86_64-libxml2 mingw-w64-x86_64-libjpeg-turbo mingw-w64-x86_64-libpng mingw-w64-x86_64-ffmpeg mingw-w64-x86_64-ninja

cp /mingw64/bin/ar.exe /mingw64/bin/x86_64-w64-mingw32-ar.exe & cp /mingw64/bin/ranlib.exe /mingw64/bin/x86_64-w64-mingw32-ranlib.exe & cp /mingw64/bin/windres.exe /mingw64/bin/x86_64-w64-mingw32-windres.exe & cp /mingw64/bin/objcopy.exe /mingw64/bin/x86_64-w64-mingw32-objcopy.exe  & cp /mingw64/bin/nm.exe /mingw64/bin/x86_64-w64-mingw32-nm.exe & cp /mingw64/bin/strip.exe /mingw64/bin/x86_64-w64-mingw32-strip.exe
```

3. Pull down the source code of vSoC along with the dependencies with:

```bash
git clone https://github.com/VirtualSoC/vsoc.git
cd vsoc
git submodule update --init --recursive
cd ..
```

4. Download vSoC external dependencies. [`glfw-touch`](https://github.com/torkeldanielsson/glfw/tree/touch) and [`cimgui`](https://github.com/cimgui/cimgui) are not available in msys2, and you need to build them by yourselves. Alternatively, we provide prebuilt binaries to ease your building. Download the prebuilt deps with the following commands.

```bash
wget https://github.com/VirtualSoC/vsoc/releases/download/deps/deps_win.zip
unzip deps_win.zip
``` 

5. Configure and build the emulator. It typically takes ~15 minutes to complete, depending on the hardware.

```bash
export BASE_DIR=`pwd`
export LIBRARY_PATH="$BASE_DIR/lib/"
export PKG_CONFIG_PATH="$BASE_DIR/lib/pkgconfig/"

cd vsoc
./configure --cross-prefix=x86_64-w64-mingw32- --extra-cflags="-I$BASE_DIR/include" --extra-ldflags="-L$BASE_DIR/lib" --prefix="$BASE_DIR" --bindir="$BASE_DIR/bin" --disable-gtk --enable-sdl --target-list=x86_64-softmmu --disable-werror
make install -j$(nproc)
cd ..
```

Note: `./configure` may report an error like this: `OSError: [WinError 1314] a required privilege is not held by the client`. That error does not affect the building and functioning of vSoC and can be ignored.

6. When the build completes, please extract the guest image as well as `run.sh` from the vSoC binary. You can choose either the Android image or the OpenHarmony image.

```bash
# Android image
wget https://github.com/VirtualSoC/vsoc/releases/download/beta-2408/vsoc_android_win_amd64.zip
unzip vsoc_android_win_amd64.zip img/* run.sh
```

```bash
# OpenHarmony image
wget https://github.com/VirtualSoC/vsoc/releases/download/beta-2408/vsoc_ohos_win_amd64.zip
unzip vsoc_ohos_win_amd64.zip img/* run.sh
```

7. Use `run.sh` to start vSoC.

```bash
bash run.sh
```

## macOS

1. Download and install Homebrew following the instructions at [https://brew.sh/](https://brew.sh/).

2. Open the macOS terminal and install dependencies using:

```bash
brew install libffi gettext pkg-config autoconf automake pixman ffmpeg wget ninja meson glew
```

3. Pull down vSoC source code with:

```bash
git clone https://github.com/VirtualSoC/vsoc.git
cd vsoc
git submodule update --init --recursive
cd ..
```

4. Download vSoC external dependencies. [`glfw-touch`](https://github.com/torkeldanielsson/glfw/tree/touch) and [`cimgui`](https://github.com/cimgui/cimgui) are not available in homebrew, and you need to build them by yourselves. Alternatively, we provide prebuilt binaries to ease your building. Download the prebuilt deps with the following commands.

```bash
wget https://github.com/VirtualSoC/vsoc/releases/download/deps/deps_mac.zip
unzip deps_mac.zip
``` 

5. Configure and build the emulator. It typically takes ~15 minutes to complete, depending on the hardware.

```bash
export BASE_DIR=`pwd`
export LIBRARY_PATH="$BASE_DIR/lib:/opt/homebrew/lib"
export PKG_CONFIG_PATH="$BASE_DIR/lib/pkgconfig/"

cd vsoc
./configure --extra-cflags="-I$BASE_DIR/include" --extra-ldflags="-L$BASE_DIR/lib" --prefix="$BASE_DIR" --bindir="$BASE_DIR/bin" --enable-hvf --target-list=x86_64-softmmu,aarch64-softmmu --disable-werror
make install -j8
cd ..
```

6. When the build completes, please extract the guest image from the vSoC binary. We haven't set up macOS binary packaging yet, so we will extract the image from the Windows binary for now. You can choose either the Android image or the OpenHarmony image.

```bash
# Android image
wget https://github.com/VirtualSoC/vsoc/releases/download/beta-2408/vsoc_android_win_amd64.zip
unzip vsoc_android_win_amd64.zip img/*
```

```bash
# OpenHarmony image
wget https://github.com/VirtualSoC/vsoc/releases/download/beta-2408/vsoc_ohos_win_amd64.zip
unzip vsoc_ohos_win_amd64.zip img/*
```

7. Start vSoC with the following command. If you are running vSoC guest images on ARM CPUs, you may need to remove the '-accel hvf' argument.

```bash
# Android
cd bin
./qemu-system-x86_64 -accel hvf -cpu android64 -m 8192 -smp 8 -machine usb=on -device usb-kbd -device usb-tablet -device intel-hda -device hda-duplex -netdev user,id=cell -device virtio-net-pci,netdev=cell -netdev user,id=wlan -device virtio-net-pci,netdev=wlan -kernel ../img/kernel -append "nokaslr no_timer_check console=ttyS0 RAMDISK=vdb DATA=vdc quiet" -initrd ../img/initrd.img -drive index=0,if=virtio,id=system,file=../img/system.img,format=raw -drive index=1,if=virtio,id=ramdisk,file=../img/ramdisk.img,format=raw -drive index=2,if=virtio,id=userdata,file=../img/userdata.qcow2,format=qcow2 -device teleport,display_width=3840,display_height=2160
```

```bash
# OpenHarmony
cd bin
./qemu-system-x86_64 -accel hvf -cpu android64 -m 8192 -smp 8 -drive if=none,file=../img/updater.img,format=raw,id=updater,index=0 -device virtio-blk-pci,drive=updater -drive if=none,file=../img/system.img,format=raw,id=system,index=1 -device virtio-blk-pci,drive=system -drive if=none,file=../img/vendor.img,format=raw,id=vendor,index=2 -device virtio-blk-pci,drive=vendor -drive if=none,file=../img/userdata.img,format=raw,id=userdata,index=3 -device virtio-blk-pci,drive=userdata -kernel ../img/bzImage -initrd ../img/ramdisk.img -append "nokaslr earlycon=pl011,0x9000000 no_timer_check console=ttyS0,115200 init=/bin/init debug hardware=qemu default_boot_device=a003e00.virtio_mmio ohos.required_mount.system=/dev/block/vdb@/usr@ext4@ro,barrier=1@wait,required ohos.required_mount.vendor=/dev/block/vdc@/vendor@ext4@ro,barrier=1@wait,required ohos.required_mount.data=/dev/block/vdd@/data@ext4@nosuid,nodev,noatime,barrier=1,data=ordered,noauto_da_alloc@wait,reservedsize=104857600,required" -device intel-hda -device hda-duplex -netdev user,id=cell -device virtio-net-pci,netdev=cell -netdev user,id=wlan -device virtio-net-pci,netdev=wlan -device teleport,window_width=540,window_height=960,keep_window_scale=on,display_width=720,display_height=1280,phy_width=1080,phy_height=1920 -L pc-bios > ../log.txt 2>&1
```

## Guest Images

The source code and the building of the guest systems is complex, and we are still organizing it. You can check released code [here](https://github.com/VirtualSoC/). We are also working on the documentation for building the guest systems, which will be available soon.

For now, we provide prebuilt guest images for Android and OpenHarmony. You can download them from the releases page.
