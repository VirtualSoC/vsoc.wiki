
## Installing the apps

A total of 50 emerging apps are involved in the evaluation. To ease reproductions, we have assembled an archive that contains all the app packages involved in the evaluation. 

1. Please download and decompress the package [here](https://github.com/VirtualSoC/vsoc-figures/releases/download/apps-evaluated/apps_evaluated.zip).
2. If you want to use the video resources below (in the [UHD video and 360 video](#uhd-video-and-360-video) section), you can create a `videos` directory in the root directory of the package and download the videos into it.
3. Ensure that the target emulator is running and the `adb` connections have been set up.
4. Run `python3 prepare_apps.py` in the root directory of the package. The apps and the (optional) videos will be automatically installed.
5. If you encounter errors during installation, you can restart adb with `adb kill-server`, reboot the emulator and try again. If the error persists, please manually install the apps/videos using the `adb install APP_PACKAGE_NAME.apk` or `adb push PATH_TO_VIDEO /sdcard/` command.

Alternatively, the apps can be downloaded from the Google Play store bundled with the emulators. In some rare cases, apps might not show up in Google Play. You can instead use [Apkpure](https://apkpure.com/) to download the `.apk` package of the app, and manually install it via adb: `adb install APP_PACKAGE_NAME.apk`.

## Configuring the apps

We carefully control the runtime workloads of the apps. To replicate the evaluation, it is recommended that you configure the resources and settings for the following apps.

### UHD video and 360 video

We play local videos instead of network videos during evaluation, in order to prevent network variations from affecting the results. You can download the videos [here](https://drive.google.com/drive/folders/1fKdt2Vkl85X0q-GxcRm13p6N2T_ROb2d?usp=sharing).

After downloading, you can use the script provided above to push the videos into the emulator. Alternatively, you can manually push the videos using `adb push PATH_TO_VIDEO /sdcard/`.

For UHD video apps, please play videos with `uhd_` prefix; for 360 videos, please use videos with `360_` prefix.

### Livestream

For similar reasons, livestream apps also need to stream to a local network. Therefore, we need to first set up a livestream server, which is responsible for receiving and displaying the live video feed. We use `nginx`, a popular web server, as the livestream server. We use RTMP as the livestream protocol, as it is universally supported by livestream platforms.

To prevent `nginx` from influencing evaluation results, we host the server in a dedicated machine connected to the evaluation PC via ethernet (see [here](Hardware-Setup#livestream-server) for hardware configuration). Please configure `nginx` as follows.

* **Windows.** Download the prebuilt `nginx` binary with RTMP support [here](https://github.com/illuspas/nginx-rtmp-win32/archive/refs/heads/dev.zip). Unzip the file and click on `nginx.exe` to start the server. You can verify that the server is running by opening `http://localhost:8080` in your browser.

* **Linux.** 

  - Begin by running the following commands to update your package listings and install the `nginx` module.

    ```shell
    sudo apt update
    sudo apt install libnginx-mod-rtmp
    ```

  - Using `nano` or your favorite text editor, open `nginx`'s main configuration file, `/etc/nginx/nginx.conf`, and add the following configuration block to the end of the file.

    ```conf
    ...
    rtmp {
        server {
            listen 1935;  # RTMP port
            chunk_size 4096;
    
            application live {
                live on;
                record off;
            }
        }
    }
    ```

  - Now you can reload `nginx` with your changes.

    ```shell
    sudo systemctl reload nginx.service
    ```

    If your `nginx` service is not on, simply use the command below.

    ```shell
    sudo nginx
    ```

After setting up the server, please configure the streaming settings in the livestream app. If the app asks for an RTMP url and a stream key (as shown in the figure below), enter the url as `rtmp://SERVER-IP-ADDRESS/live`, and the stream key to be `123`. You can set other stream keys as well; just make sure to enter the same stream key when [measuring FPS](Reproducing-Results#fps-measurement) later.

![assets/eval_streamkey_1.png](assets/eval_streamkey_1.png)

If the app does not have a dedicated field for stream key, append the stream key to the RTMP url (e.g., `rtmp://SERVER-IP-ADDRESS/live/123`), as shown in the picture below.

![assets/eval_streamkey_2.png](assets/eval_streamkey_2.png)

Do not forget to configure the streaming resolution to be `3840×2160` / `Match display` and frame rate to be `60` as well. These options are usually found in the app settings. If the app does not support `3840×2160` on a specific emulator, please use the highest resolution available.

![assets/eval_livestream_1.png](assets/eval_livestream_1.png)
