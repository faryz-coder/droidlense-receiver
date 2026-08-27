# DroidLense Webcam — Desktop Receiver

Turns your Android phone into a webcam on this PC.

> ## Windows only
>
> This receiver runs on **Windows** and nowhere else. It is not available for
> macOS, Linux, ChromeOS or iPad, and there is no plan for it. The tools it
> depends on are Windows programs.

Nothing to install for this program itself — no Python, no setup. Just run
**DroidLense.exe** in this folder.

---

## Before you start

**On your phone:** install the DroidLense Webcam app, activate it, and press
START STREAMING.

**On this PC:** install these two, in this order. Both are free.

1. **OBS Studio** — https://obsproject.com/
2. **DistroAV** (the NDI plugin for OBS) —
   https://github.com/DistroAV/DistroAV/releases/tag/6.2.1

You need **both** to use the phone as a camera in WhatsApp, Zoom or Teams. OBS
receives the phone's video, and DistroAV publishes it over NDI so those apps can
select it as a webcam. See the WhatsApp / Zoom / Teams section below.

If you only want to watch the stream on this PC, neither is needed — use
**Preview only** and you are done.

**First launch:** Windows will show a blue "Windows protected your PC" warning
because this build is not code-signed. Click **More info**, then
**Run anyway**. This happens once.

---

## Quick start

1. Run **DroidLense.exe**.
2. Choose how the phone is connected:
   - **Wi-Fi** — phone and PC on the same network. Press **Scan** and it will
     find the phone, or type the address shown in the app.
   - **USB** — needs USB debugging enabled on the phone. No Wi-Fi required.
     `adb` is bundled, so there is nothing to install.
3. Choose the output:
   - **Virtual camera** — publishes to OBS Virtual Camera so other apps see it.
   - **Preview only** — shows the video here without taking the camera device.
4. Press **START**.

Make sure the transport selected here matches the one selected in the phone app.

---

## Using it in WhatsApp, Zoom or Teams

These apps need the video to arrive as a proper camera device, and the reliable
way to do that is **OBS + NDI**. There are three links in the chain:

```
phone  ->  DroidLense (Preview only)  ->  OBS  ->  NDI  ->  WhatsApp / Zoom / Teams
```

### Step 1 — get the phone's video into OBS

In DroidLense, select **Preview only**. Copy the URL shown next to the output
setting — it looks like `http://192.168.1.50:5000/mjpeg` on Wi-Fi, or
`http://localhost:5000/mjpeg` over USB.

In OBS: **Sources → + → Browser**, untick *Local file*, paste the URL, and set
the width and height to **1280 x 720**.

You should now see the phone's camera in OBS. A **VLC Video Source** works too
if you prefer.

### Step 2 — publish it over NDI

Install **DistroAV** (link above) if you have not already, then restart OBS.

In OBS: **Tools → DistroAV NDI Settings**, and turn on the **Main Output**.

### Step 3 — turn NDI into a webcam

1. Open the **NDI launcher** that DistroAV installed.
2. Choose **Webcam**.
3. Look in the **system tray** and click **NDI Webcam**.
4. Select **your computer's name**, then choose your active **OBS output**
   stream.

### Step 4 — pick it in the call

In WhatsApp, Zoom or Teams, open the camera settings and select the **NDI**
camera.

If the app does not list it, close and reopen that app — most read the camera
list once when they start.

> **Why not the built-in Virtual camera option?** DroidLense can publish
> straight to OBS Virtual Camera, and that is simpler when it works — worth
> trying first for browser-based calls. But several desktop apps will not accept
> it, which is what the NDI route above solves. Note also that DroidLense's
> virtual camera output and OBS's own **Start Virtual Camera** cannot both run:
> they write to the same device, so whichever starts first wins. Use **Preview
> only** whenever OBS is in the chain.

---

## If something does not work

**"Could not reach the phone"**
Check that streaming is started in the app, and that the transport selected
there matches the one selected here. On Wi-Fi, both devices must be on the same
network — some routers isolate connected devices from each other, in which case
use USB.

**"Could not open a virtual camera"**
Install OBS Studio. If you just installed it, restart the PC, or run OBS once
(Tools → Start Virtual Camera, then stop) so the device registers. If OBS is
already running its own virtual camera, stop it — both cannot run at once.

**WhatsApp, Zoom or Teams does not list the NDI camera**
Work back along the chain: is the phone's video visible in OBS? Is the DistroAV
**Main Output** switched on? Is **NDI Webcam** running in the system tray with
your computer and OBS output selected? Then close and reopen the calling app —
it reads the camera list at startup.

**"No authorised device found over USB"**
Enable USB debugging on the phone (Developer options), plug it in, and accept
the "Allow USB debugging?" prompt that appears on the phone.

**Video looks stretched or sideways**
Set ORIENTATION in the phone app to LANDSCAPE rather than AUTO. With auto-rotate
switched off, the phone reports itself as upright no matter how it is held.

**Nothing appears in the preview**
Try the phone's own test page in a browser: `http://<phone-ip>:<port>/`. If that
is blank too, the problem is on the phone or the network, not here.

---

## Licensing — please read before sharing this folder

This build includes components licensed under the **GNU GPL v2**
(`pyvirtualcam`, and an FFmpeg build containing x264/x265).

Using it yourself is unrestricted. **Passing this folder to anyone else counts
as distribution under the GPL**, which would require the whole bundle to be
offered under GPL-2.0 with its source code. Please do not redistribute it.

The DroidLense Android app itself is separate and is not affected by this.
