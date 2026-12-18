<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-band-zh-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-band-zh-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-band-zh-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-band-zh-light.webp" width="880" alt="手环。它能做什么，怎么刷固件，怎么用控制台。"></picture>

[English](Wristband) · **简体中文**

手环是 M5StickC Plus（或 Plus2），戴在手腕上，和手机一起用。固件也能编译到 M5StickS3。手环会亮起你选的那张卡片的颜色，跟着现场的节拍闪，按侧键可以换卡片。有人向你招手会提醒你，按住按键或者抬手挥一挥就能回应。LET'S GUESS 的每个答案都会告诉你对错。配对成功时显示见面号码，两个手环碰一下，或者按住侧键，就表示找到对方了。在手腕上也能发起和回应 LET'S FINISH、解除配对，还能通过无线电听到附近的其他手环。三四个人的见面里，每个人的手环显示同一个号码，有一个人按住侧键就算整组，所有人都说找到了，手环才会播放找到的提示。让新的人加入，要在手机上回答。

- [The wristband, step by step](https://github.com/LewisSwan24/on-the-beat/blob/main/docs/wristband-guide.md)（英文）是使用者需要的全部：Wi-Fi、配对、每个界面上的每个按键、灯光和声音、出问题怎么办。手机上的 **Your wristband** 页面也是同样的内容。
- [docs/wristband.md](https://github.com/LewisSwan24/on-the-beat/blob/main/docs/wristband.md)（英文）讲内部怎么工作，固件怎么编译。

## 用手机设置 Wi-Fi

如果手环听不到任何它认识的网络，会显示 `NO WI-FI`。按住 SIDE，手环会变成一个自己的 Wi-Fi（`OTB-` 加四个字母），屏幕上显示一个码。用手机连上它，选好网络，输入密码，再点 SAVE AND RESTART。手环记得最后设置的三个网络和编译时写进去的那个，会连上能听到的最新的一个。网络必须是 2.4 GHz，也不能有登录页面，手机热点就可以。

## 关机和开机

- **关机：** 同时按住屏幕键和侧键 3 秒。屏幕先在进度条上显示 `POWER OFF`，再显示 `POWER BUTTON: ON`，然后电源芯片切断电源，什么都不运行，也不耗电。在 StickC Plus 上，按住电源键也一样。
- **开机：** 按电源键。
- **插着线不能关机。** 插着 USB 线时，芯片会马上重新开机，所以手环会显示 `UNPLUG` / `TO TURN IT OFF`，并保持开着。插着线时只充电，不耗电。
- **自动关机：** 没有人配对、没插线、30 分钟没按过键的手环会自己关机，演出后忘在包里，也不会耗一整晚的电。定位标记从不自动关机。
- 关掉的手环，在手机上显示为 `OFF`，不是 `OFFLINE`。

## 刷现成的固件

每个[发布版本](https://github.com/LewisSwan24/on-the-beat/releases)都为每种手环附一个完整镜像，从 `0x0` 整个刷进去，引导程序和分区表都包含在内。

```
esptool.py --port COM9 write_flash 0x0 otb-wristband-full.bin                    # M5StickC Plus
esptool.py --chip esp32s3 --port COM8 write_flash 0x0 otb-wristband-s3-full.bin  # M5StickS3
```

还是出厂固件的 StickS3，要先按住侧键进入下载模式。这些镜像里没有 Wi-Fi，也没有中继地址：Wi-Fi 用手机（见上文）或控制台设置，中继地址用控制台设置。

## 自己编译

```
cd firmware
pio run -t upload                 # M5StickC Plus
pio run -e m5sticks3 -t upload    # M5StickS3
pio device monitor                # 打开控制台
```

## 控制台

波特率 115200。最先用到的几个命令：

- `ssid <名称>` 和 `pass <密码>`：设置一个 Wi-Fi，重启后还在，最多记住最后三个。
- `relay https://on-the-beat.fly.dev`，或者 `npm run tunnel` 打出来的地址。
- `show`：Wi-Fi、中继、电量、正在显示什么、听到了谁。
- `channel <n>`：只在这个信道上连 Wi-Fi，这样一晚的所有手环都能互相听到。`channel 0` 表示任意信道。
- `forget`：清空所有设置。
- `off`：马上关机（插着 USB 时只会显示 `UNPLUG`）。`hold both` 会按住两个按键，时间和关机需要的一样长。

`press`、`hold`、`face`、`snap`、`turn`、`near` 和 `marker` 见 [docs/wristband.md](https://github.com/LewisSwan24/on-the-beat/blob/main/docs/wristband.md)（英文）。
