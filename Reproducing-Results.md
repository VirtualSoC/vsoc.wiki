
This document guides you to reproduce the experimental results in our paper.

### 1. Emulator Configuration

### Hardware Setup

As noted in the artifact claim, please check your hardware setup in the [Hardware Setup](https://github.com/VirtualSoC/vsoc/wiki/Hardware-Setup) page.

### vSoC configuration

If you followed the artifact README to run vSoC, the emulator is already configured with the same parameters that we use to carry out the evaluation.

More concretely, vSoC is configured with a 8-core virtual CPU, 8 GB memory, 32 GB storage and a UHD (3840×2160) display. We changed the device model of vSoC to a Samsung Galaxy model to avoid emulator detection, so some mobile apps may report vSoC as a Samsung Galaxy phone.

In our paper, we run the evaluations on five other mainstream emulators to compare their performance with vSoC. If you want to do it as well, please follow the guide in the [Other Emulators](Other-Emulators) page to install the emulators.

### 2. Running the Apps

A total of 50 emerging apps as well as top-25 popular Android apps are involved in the evaluation. The complete list of apps is provided in the [Mobile Apps Evaluated](Mobile-Apps-Evaluated) page. Please refer to the [App Configuration](App-Configuration) page to install and configure the apps.

### 3. Measurement Setup (emerging apps)

To allow for precise reproduction, the measurement of app performance is carried out with rigorness.

To faithfully show the true performance of the apps, the FPS/latency are only measured during video playback / camera streaming / AR streaming / livestreams. We do not measure FPS/latency in static app UIs (e.g., main menu).

If you encounter any problems in the measurement, please consult [Troubleshooting](#5-troubleshooting). If it does not help, please consider opening a Github issue.

#### FPS measurement

FPS measurement of the apps (except livestream apps) are done with [AndroidPerf](https://github.com/andylin-hao/AndroidPerf), a Android profiling tool that parses FPS data by using the `dumpsys` command available from the adb shell. We use `AndroidPerf` instead of other tools (e.g., `PerfDog` or `Solopi`), because it can reliably show FPS in apps with multiple rendering surfaces, which AR apps usually do.

To facilitate data collection and plotting, we changed its data logging functions, and provided the binary file of our changed version [here](https://github.com/VirtualSoC/AndroidPerf/releases/download/v0.1/AndroidPerfWithLog.zip). To use the tool, please download and unzip it. Click `AndroidPerfWithLog.exe` to start the profiler. As shown in the figure below, please select the emulator in the first dropdown widget, and select the target app in the second dropdown widget. Click `Start` at the bottom to begin measuring. In the paper, the FPS of each app is measured for 5 minutes. Be sure to click the `end` button after completing the test. 

After clicking the `end` button, the program will generate a `PACKAGENAME_perf.txt` file corresponding to the app package name in the current working directory, which contains the FPS information recorded during the test.

If you are using *Linux*, you need to use the `AndroidPerfLinux.jar` file included in the [AndroidPerfWithLog](https://github.com/VirtualSoC/AndroidPerf/releases/download/v0.1/AndroidPerfWithLog.zip) archive provided above. Specifically, you should run the command `java -jar AndroidPerfLinux.jar` in that directory, and please ensure that your local Java version is higher than Java 15.

Note: if you do not see anything in the dropdown widgets, please make sure that you have connected to the emulator through adb. You can check your connection with `adb devices`. If still nothing shows up, kill your adb server (`adb kill-server`) and retry.

![assets/eval_fps.png](assets/eval_fps.png)

FPS measurement of livestream apps is a little different, because the FPS of the livestream video feed is different from the FPS of the app.
When measuring app FPS, we only take the frame rate of the *foreground* app window into account. When livestream apps stream in the *background*, it has no foreground window (so the app FPS is 0), but the video stream is still continuously feed to the RTMP server (so the video FPS is non-zero).

We measure the FPS of the video feed by using an [instrumented version](https://github.com/VirtualSoC/FFmpeg) of `ffmpeg` to play the stream and record the number of frames played. You can download the prebuilt binary [here](https://github.com/VirtualSoC/FFmpeg/releases/download/perf-release/ffplay_win_amd64.zip) for windows or [here](https://github.com/VirtualSoC/FFmpeg/releases/download/perf-release/ffplay_linux_amd64.zip) for Linux, on the server machine. Unpack the zip, and you will find the `ffplay` executable in the `ffplay` directory.

When the livestream server is running and the app is streaming, you can use the following command to start recording FPS.

```bash
./ffplay/ffplay -f live_flv -fast -x 1280 -y 720 -fflags nobuffer -flags low_delay -strict experimental -vf "setpts=N/60/TB" -af "asetpts=N/60/TB" -noframedrop -i "rtmp://localhost:1935/live/123" 
# 123 is the stream key. make sure that it matches the stream key you configure in the app.
```

The FPS will be printed on the terminal in red. Note that the `time` field in the log is relative time (used by `ffplay` internally).

![assets/eval_livestream_ffmpeg.png](assets/eval_livestream_ffmpeg.png)

#### Latency measurement

To measure motion-to-photon latency, we use a high-speed camera to record videos of user interactions with the apps with a frame rate of 2000 FPS at Full-HD. We position the camera at the side of the device screen, so that both user actions and the computer screen can be clearly observed.

Note: considering that professional high-speed cameras can be expensive, you can use the slow motion mode of smartphone cameras for a rough measurement. High-end smartphones can provide a capture frame rate of 480 FPS, and from our experience, they typically incur <20 ms of error.

To ease recognition of user actions, for camera and AR apps, we use flashlights to produce sudden luminance changes on camera streams. For livestream apps, we flash the screen contents of the emulators using the built-in developer tools of Android. More concretely, please enable developer options following the [official Android guide](https://developer.android.com/studio/debug/dev-options#enable), scroll down the option list and find `Window animation scale`, `Transition animation scale`, and `Animator duration scale`. Set all the three options to `off`, and every UI change of the Android system will be sudden and easy to recognize.

![assets/eval_dev_tools.png](assets/eval_dev_tools.png)

For each app, we record 10 of such user interactions and compute the average latency.

For the recorded videos, we examine the frames to recognize the timestamp when the user action happens, as well as the timestamp when the corresponding response of the action manifests. We use `Adobe Premiere Pro 2024` for frame examination, but any video player/editor that supports frame-by-frame playback (e.g., `Potplayer` and `VLC`) should work fine.

Take latency measurement of a typical camera app for example. Suppose that the user turns on the flashlight at frame `X`, and the action is reflected in the emulator screen at frame `Y`. Then the latency of the camera app is `latency = (Y - X) / 2000 (s) = (Y - X) / 2 (ms)` (substitute `2000` with the frame rate of your camera).

In this way, the motion-to-photon latency can be calculated, with a negligible error of up to two frames (`error = 2 / 2000 (s) = 1 (ms)`) introduced by the camera.

### 4. Measurement Setup (top popular apps)

Measuring the FPS of top popular apps are much easier than emerging apps because we do not have to limit the measurement among video playback / camera streaming / AR streaming / livestreams. Therefore, most of the steps can be automated.

We have written a script that automatically measures and records the FPS of the apps to ease your reproduction. 

1. To begin with, please ensure that you have established an adb connection with the emulator.
2. Please extract the script `auto_collect_normal_app_fps.py` from the app package you downloaded in [App Configuration](App-Configuration#installing-the-apps) and execute `python3 auto_collect_normal_app_fps.py`. Enter the name of your current emulator (`vSoC`, `GAE`, `Trinity`, `LD`, `BS`) according to the prompt.
3. Please wait until the measurement completes. It typically takes ~2 hours to complete for each emulator.
4. Please extract the script `calc_normal_fps_from_file.py` from the app package in step 2 and execute `python3 calc_normal_fps_from_file.py` to obtain the average FPS of each emulator. The script will also plot a quick figure for your reference.

### 5. Trading Accuracy for Simplicity

We acknowledge that the entire evaluation process is time-consuming. Therefore, we provide a number of possible suggestions to shorten the evaluation while bringing reasonable impact on the accuracy of the results.

1. Adjust the FPS test time of one app from 5 minutes to 1 minute. During the evaluation we discover that the frame rate and the latency of most apps remain quite stable throughout the 5-minute period, especially on the high-end desktop PC when thermal throttling is less common.

2. When measuring latency, focus on evaluating apps from different categories, and skip those in the same category according to the time constraints. Our evaluation shows that latency usually shows minimal variation among apps of the same category except for livestream apps on QEMU-KVM. 

### 6. Troubleshooting

> Opening camera apps leads to a segmentation fault of the emulator. 

This can happen if you are running vSoC on Intel GPUs. You can double-check the GPU vSoC is using in [Hardware Setup](Hardware-Setup).

If you are using an NVIDIA GPU and vSoC still crashes, please open a Github issue.

> When I am using cameras in vSoC, camera images are stretched.

That is expected behavior because most desktop cameras stream at 16:9, while in mobile systems the default aspect ratio is 4:3. Therefore, distortions will happen if the app does not handle 16:9 streams well. We are considering to add automatic cropping to 16:9 camera streams for better compatibility. 

> Camera apps became unresponsive as soon as I touched the shutter button.

Right now, snapshot and recording functionalities are not fully implemented, so triggering shutter buttons will lead to undefined behavior. For the evaluation you can focus on the preview, since FPS/latency does not make sense in snapshots.

> When livestreaming, the livestream video feed is upside down. What happened?

We are aware of the issue, and right now we think it is caused by how Android handles textures. We are working towards a fix.

It seems a convention in Android to draw textures upside-down and flip it again in the display, so that the final displayed image is correct. Nevertheless, Android does not flip the textures in streaming, so we have to flip them by ourselves.
