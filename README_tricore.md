# TriCore OpenOCD

Patched OpenOCD for flashing Infineon AURIX boards (TC375, TC397, TC4D7)
on Linux. Replaces the Windows-only MemTool flow.

## Prerequisites

- Linux x86_64 (tested on Ubuntu 22.04)
- Infineon AURIX board with on-board DAS/JDS debugger
- Build tools:

  ```
  sudo apt install build-essential git autoconf libtool pkg-config libusb-1.0-0-dev
  ```

### Required downloads

- DAS package (TAS server) from Infineon - free account required:
  https://softwaretools-hosting.infineon.com/packages/com.ifx.tb.tool.infineontoolaccesssockettas/versions/8.3.0/artifacts/DAS_8.3.0_linux_x64.deb/download

- libftd2xx Linux x86_64 driver from FTDI - direct download:
  https://ftdichip.com/wp-content/uploads/2025/11/libftd2xx-linux-x86_64-1.4.34.tgz

Both files are needed by `tas_server` at runtime. Save them to your
`~/Downloads` (or wherever) and reference in step 2 below.

## Install

Pick an install prefix. Examples below use `$HOME/aurix`. `/opt/aurix`
also works.

### 1. Clone

```
git clone <your_repo_url>
cd openocd
```

### 2. Stage the Infineon tarballs

```
mkdir -p setup_tools
cp ~/Downloads/DAS_v8_x_Linux.tar.gz                 setup_tools/
cp ~/Downloads/libftd2xx-linux-x86_64-1.4.34.tgz     setup_tools/
```

### 3. Extract DAS and place libftd2xx next to tas_server

```
mkdir -p $HOME/aurix/das
tar xf setup_tools/DAS_v8_x_Linux.tar.gz -C $HOME/aurix/das

TAS_DIR=$(dirname $(find $HOME/aurix/das -name tas_server -type f | head -1))
echo "tas_server at: $TAS_DIR"

mkdir -p /tmp/ftdi
tar xf setup_tools/libftd2xx-linux-x86_64-1.4.34.tgz -C /tmp/ftdi
cp -P /tmp/ftdi/*/libftd2xx.so* "$TAS_DIR/"
( cd "$TAS_DIR" && ln -sf libftd2xx.so.* libftd2xx.so )
rm -rf /tmp/ftdi
```

### 4. Build and install openocd

```
./bootstrap
mkdir build && cd build
../configure --prefix=$HOME/aurix \
             --enable-tas-client --enable-ftdi --enable-jlink --enable-stlink
make -j$(nproc)
make install
cd ..
```

### 5. udev rule

```
sudo tee /etc/udev/rules.d/99-infineon-aurix.rules >/dev/null <<'EOF'
SUBSYSTEM=="usb", ATTRS{idVendor}=="058b", MODE="0666", GROUP="plugdev"
SUBSYSTEM=="usb", ATTRS{idVendor}=="0403", MODE="0666", GROUP="plugdev"
EOF
sudo udevadm control --reload-rules
sudo udevadm trigger
sudo usermod -aG plugdev $USER
```

Logout and back in if you weren't already in `plugdev`.

## Use

### Start the TAS server (once per boot)

```
cd $TAS_DIR    # the path printed in step 3
LD_LIBRARY_PATH=. ./tas_server &
```

Listens on TCP 24817. Confirm with:

```
ss -ltn | grep 24817
```

### Flash a board

```
$HOME/aurix/bin/openocd \
    -f board/infineon/<board.cfg> \
    -s $HOME/aurix/share/openocd/scripts \
    -c "init" -c "reset halt" \
    -c "program /path/to/nuttx.hex verify reset exit"
```

Replace `<board.cfg>` with one of:

| Board                | cfg                       |
|----------------------|---------------------------|
| KIT_A2G_TC375_LITE   | kit_a2g_tc375_lite.cfg    |
| KIT_A2G_TC397_5V_TRB | kit_a2g_tc397_5v_trb.cfg  |
| KIT_A3G_TC4D7_LITE   | kit_a3g_tc4d7_lite.cfg    |

More variants are in `$HOME/aurix/share/openocd/scripts/board/infineon/`.

The flash command works with `.hex`, `.elf`, or `.bin`. For `.bin` add
the load address and `bin` keyword:

```
-c "program /path/to/nuttx.bin 0x80000000 bin verify reset exit"
```

### Probe before flashing (optional sanity check)

```
$HOME/aurix/bin/openocd \
    -f board/infineon/<board.cfg> \
    -s $HOME/aurix/share/openocd/scripts \
    -c "init" -c "halt" -c "flash banks" -c "exit"
```

Lists declared banks. Confirms the cfg loaded and the chip is reachable.
