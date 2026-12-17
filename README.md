<div align="center">

# RAINBOX v1.0 

<a href="http://www.youtube.com/watch?feature=player_embedded&v=l_kq_5fP2IE" target="_blank">
 <img src="https://i9.ytimg.com/vi/l_kq_5fP2IE/mqdefault.jpg?sqp=COTcj9kG-oaymwEmCMACELQB8quKqQMa8AEB-AH-DoACuAiKAgwIABABGEAgQCh_MA8=&rs=AOn4CLCoofXyOn0KD-I5L8yhiI9cheghPA" alt="Watch the video" width="240" height="180" border="10" />
</a>

**youtube for sound demo above**

## RASPBERRY PI GROOVEBOX

**A custom-built hardware instrument powered by SunVox**

`RASPBERRY PI 4` · `ARDUINO UNO` · `KY-040` · `MIDI` · `SUNVOX`

---

*A self-contained music workstation, designed, assembled and configured around the hardware available to me.*

</div>

---

## 00 — PROJECT BRIEF

This project is a custom Raspberry Pi 4 groovebox built around [SunVox](https://www.warmplace.ru/soft/sunvox/), with an Arduino Uno providing physical MIDI control through three KY-040 rotary encoders.

I developed my own version of this build because documentation available during development was either outdated or written for different hardware configurations. The aim was to bring together a Linux-based audio environment, a modular music application and custom physical controls in one portable instrument.

The project combines embedded electronics, Linux configuration, Python programming and MIDI communication.

### What it does

- Runs SunVox 2.1 as the central music workstation.
- Provides physical rotary control through three Arduino-connected encoders.
- Converts encoder movements into MIDI Control Change messages.
- Supports USB MIDI keyboard input.
- Provides a 7-inch HDMI touchscreen interface.
- Supports connection of an external audio interface for audio routing and modular effects experimentation.

The intended workflow is similar in spirit to a hardware groovebox, while retaining the flexibility of SunVox's modular environment.

---

## 01 — SYSTEM ARCHITECTURE

The Arduino reads the physical controls and sends serial data to the Raspberry Pi. A Python bridge running locally on the Pi converts that data into MIDI messages for SunVox.

```text
             PHYSICAL CONTROLS
          ┌──────────────────────┐
          │   KY-040 Encoder 01  │
          │   KY-040 Encoder 02  │
          │   KY-040 Encoder 03  │
          └──────────┬───────────┘
                     │
                     ▼
          ┌──────────────────────┐
          │     Arduino Uno      │
          │   Encoder reading    │
          │   Serial messages    │
          └──────────┬───────────┘
                     │ USB serial
                     ▼
          ┌──────────────────────┐
          │    Raspberry Pi 4    │
          │                      │
          │  Python MIDI bridge  │
          │          │           │
          │          ▼           │
          │    Virtual MIDI      │
          │          │           │
          │          ▼           │
          │       SunVox 2.1     │
          └──────────────────────┘
```

The Raspberry Pi is the main computing and music platform. The Arduino handles physical input, while the Python bridge translates serial data into MIDI Control Change messages.

The Mac was used for remote administration over SSH, not as part of the MIDI signal path.

---

## 02 — HARDWARE INVENTORY

| Quantity | Component |
|:--:|---|
| 1 | Raspberry Pi 4, 2 GB RAM |
| 1 | Arduino Uno |
| 1 | 7-inch HDMI touchscreen |
| 3 | KY-040 rotary encoders |
| 1 | Waveshare I2C audio HAT |
| 1 | HDMI to mini-HDMI cable or adapter |
| Various | Female-to-male Dupont wires |
| Various | Copper heatsinks |
| 1 | USB MIDI keyboard |
| 1 | USB-capable audio interface (optional) |
| 1 | USB-C power source / power bank |

A cooling fan is optional.

### Additional equipment

A separate computer is useful for:
- Writing and uploading Arduino firmware.
- Configuring the Raspberry Pi remotely.
- Managing files and software.

---

## 03 — SOFTWARE ENVIRONMENT

| Component | Role |
|---|---|
| RealTimePi | Raspberry Pi operating system |
| SunVox 2.1 | Modular music environment |
| Arduino IDE | Arduino programming |
| Python 3 | Serial-to-MIDI bridge |
| pySerial | Serial communication |
| Mido | MIDI message handling |
| python-rtmidi | MIDI backend |
| ALSA MIDI | Linux MIDI connectivity |

### Tested environment

The completed project used:

- Raspberry Pi 4, 2 GB RAM
- RealTimePi
- Raspbian GNU/Linux 10 (Buster)
- 32-bit ARM / armhf
- Linux kernel 5.10
- SunVox 2.1

**Compatibility note:** This is a legacy software environment. Repository availability, package dependencies and installation behaviour may differ on current Raspberry Pi OS releases. The instructions below describe the original build rather than a universal installation recipe.

---

## 04 — OPERATING SYSTEM INSTALLATION

### 4.1 Obtain RealTimePi

Download RealTimePi from:

https://unofficialpi.org/Distros/RealtimePi/

Extract the downloaded image.

Use [Raspberry Pi Imager](https://www.raspberrypi.com/software/) or [balenaEtcher](https://etcher.balena.io/) to write the image to the SD card.

### 4.2 Configure the boot files

Copy the required `cmdline.txt` and `config.txt` files to the root of the SD card, replacing the existing files.

These files are configuration-dependent. Use the versions supplied with this project rather than assuming generic Raspberry Pi settings.

### 4.3 Initial configuration

Insert the SD card and boot the Raspberry Pi.

Connect through SSH:

```bash
ssh pi@realtimepi.local
```

The original installation used the default credentials:

```text
Username: pi
Password: raspberry
```

Change default credentials before exposing the device to an untrusted network.

Open the Raspberry Pi configuration utility:

```bash
sudo raspi-config
```

Configure automatic console login as required by the installation.

The original setup also used:

```bash
sudo apt-mark hold raspberrypi-kernel
```

This was intended to prevent kernel updates from disrupting the configured audio environment.

### 4.4 Network access

Wi-Fi was configured through the terminal and Raspberry Pi configuration utility. This allowed the Pi to be administered remotely without changing the existing wired network arrangement.

The hostname used for SSH access was `realtimepi.local`.

---

## 05 — AUDIO ENVIRONMENT

Install the original audio and desktop packages:

```bash
sudo apt-get update

sudo apt-get install \
  libsdl2-2.0-0 \
  qjackctl \
  xorg \
  awesome
```

When prompted about real-time process priority, select **Yes**.

Clean the package cache:

```bash
sudo apt-get clean
```

### Installation notes

The original Buster installation required additional repository and dependency troubleshooting because the operating system had reached legacy status.

The completed installation used the legacy environment described above. These commands should not be assumed to work unchanged on a current Raspberry Pi OS release.

---

## 06 — SUNVOX 2.1 INSTALLATION

[SunVox](https://www.warmplace.ru/soft/sunvox/) is the central music environment. It provides the modular sound engine and workspace for the groovebox.

The completed project used the ARMHF Raspberry Pi build of **SunVox 2.1**.

Create a directory for executable files:

```bash
mkdir -p /home/pi/bin
cd /home/pi/bin
```

Download and extract the appropriate SunVox 2.1 ARMHF Raspberry Pi archive.

The executable used by the original installation was:

```text
sunvox/linux_arm_armhf_raspberry_pi/sunvox_lofi
```

Make the executable runnable:

```bash
chmod +x /home/pi/bin/sunvox_lofi
```

The original setup also used a launcher script:

```bash
/home/pi/bin/sunvox.sh
```

The launcher is part of the software startup configuration and should be retained alongside the executable.

---

## 07 — GLIBC 2.29 CONFIGURATION

A separate GLIBC 2.29 build was required to support the software environment used by this project.

The library was built locally and installed under `/opt/glibc`, rather than replacing the system GLIBC installation.

### 7.1 Install build dependencies

```bash
sudo apt-get install gawk bison
```

### 7.2 Download and extract GLIBC

```bash
wget -c https://ftp.gnu.org/gnu/glibc/glibc-2.29.tar.gz

tar -zxvf glibc-2.29.tar.gz
```

### 7.3 Configure a separate build directory

```bash
mkdir glibc229
cd glibc229

../glibc-2.29/configure --prefix=/opt/glibc
```

### 7.4 Compile and install

```bash
make
sudo make install
```

### 7.5 Configure the library path

The original procedure used:

```bash
export LD_LIBRARY_PATH=/opt/glibc/lib
```

This makes the separately installed library available to programs launched from that shell.

**Important:** GLIBC is a core system library. The separate installation was necessary for this build, but the system's original GLIBC should not be overwritten. Avoid applying a custom library path globally without understanding its effects on other applications.

For a reproducible setup, document the exact launcher environment used by the working installation.

---

## 08 — ARDUINO MIDI CONTROLLER

The physical controller consists of three KY-040 rotary encoders connected to an Arduino Uno.

Each encoder produces a separate MIDI Control Change value.

### Wiring

| Encoder | CLK | DT | SW |
|---|---:|---:|---:|
| 01 | D2 | D3 | D8 |
| 02 | D4 | D5 | D9 |
| 03 | D6 | D7 | D10 |

Shared connections:

- VCC → 5V
- GND → GND

The encoder push-buttons are available for future functionality.

### MIDI mapping

| Physical encoder | MIDI CC | Value range |
|---|---:|---:|
| Encoder 01 | 16 | 0–127 |
| Encoder 02 | 17 | 0–127 |
| Encoder 03 | 18 | 0–127 |

The Arduino communicates with the Raspberry Pi over USB serial at **115200 baud**.

---

## 09 — SERIAL-TO-MIDI BRIDGE

The Arduino does not directly appear as a native USB MIDI device in this configuration. A Python program handles the conversion from serial data to MIDI.

Main script:

```text
arduino_midi.py
```

Its responsibilities are to:

1. Open the Arduino serial connection.
2. Read incoming encoder values.
3. Interpret the messages as MIDI Control Change data.
4. Create MIDI messages using Mido.
5. Publish a virtual MIDI output called `Arduino Pots`.

The Raspberry Pi uses the Arduino's USB serial interface, identified in this build as:

```text
/dev/ttyUSB0
```

The bridge runs locally on the Raspberry Pi, keeping the MIDI signal path independent of the Mac.

### Python dependencies

```bash
sudo apt install \
  python3-serial \
  python3-mido \
  python3-rtmidi
```

### Background operation

The bridge was configured to run independently of an open terminal.

The system uses a systemd user service:

```text
~/.config/systemd/user/arduino-midi.service
```

This allows the bridge to operate in the background rather than requiring manual terminal startup during performance.

The virtual MIDI output is then available for use by SunVox.

---

## 10 — DISPLAY AND PHYSICAL INTERACTION

The build uses a 7-inch HDMI touchscreen.

A mouse can also be connected for configuration and operation.

### Touchscreen troubleshooting

A common source of touchscreen problems is using a USB cable that provides power but does not transmit data.

Check that the USB cable supports data transfer before investigating drivers or display configuration.

The HDMI connection carries the display signal; the touchscreen's USB connection handles touch input.

---

## 11 — DESIGN INTENT

The purpose of the project was to create a compact, self-contained music workstation rather than simply run desktop music software on a Raspberry Pi.

The physical encoders provide direct interaction with software parameters, reducing reliance on mouse-based control.

SunVox provides the modular sound environment, while the Arduino offers a straightforward and extensible hardware interface.

An external audio interface can be incorporated into the setup for additional audio routing and effects experimentation. The intended workflow takes inspiration from modular effects units such as the Poly Beebo, while using SunVox as the software-based modular environment.

The overall concept is a flexible, portable instrument that combines embedded electronics, Linux, MIDI and modular audio software.

---

## 12 — DEVELOPMENT NOTES & LESSONS

Several practical problems had to be resolved during development:

- Legacy Raspberry Pi OS repositories and unavailable package indexes.
- SDL2 installation and dependency conflicts.
- CH340/CH341 USB serial recognition.
- Identifying the correct Arduino device path.
- Converting serial encoder data into MIDI.
- Making the virtual MIDI output visible to SunVox.
- Running the MIDI bridge automatically in the background.
- Configuring Wi-Fi and SSH for remote administration.
- Resolving the GLIBC compatibility requirement for the software environment.

The most important lesson was that documentation for similar hardware does not necessarily apply to a particular combination of operating system, kernel, audio hardware and software versions.

The final working configuration was established through testing and troubleshooting rather than relying on a single existing guide.

---

## 13 — REFERENCES & ACKNOWLEDGEMENTS

This project builds on existing software and community resources.

- [SunVox – WarmPlace](https://www.warmplace.ru/soft/sunvox/)
- [RealTimePi](https://unofficialpi.org/Distros/RealtimePi/)
- [Raspberry Pi documentation](https://www.raspberrypi.com/documentation/)
- [Arduino documentation](https://docs.arduino.cc/)
- [Mido – Python MIDI library](https://mido.readthedocs.io/)
- [Python-rtmidi](https://spotlightkid.github.io/python-rtmidi/)

Additional build-specific references and contributions should be credited here as they are incorporated.

---

<div align="center">

**RAINBOX v1.0**

*An independent hardware and software integration project.*

`DESIGNED` · `BUILT` · `CONFIGURED` · `TESTED`

</div>
```
