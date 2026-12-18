<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-run-zh-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-run-zh-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-run-zh-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/on-the-beat/images/top-run-zh-light.webp" width="880" alt="运行起来。在电脑上、在真手机上，还有测试。"></picture>

[English](Running-it) · **简体中文**

完整内容在 [docs/running.md](https://github.com/LewisSwan24/on-the-beat/blob/main/docs/running.md)（英文），这里是简短版。

```
npm install
npm start            # 构建，然后在 http://localhost:8790/ 启动中继和应用
npm test             # 构建，然后跑全部测试
npm run dev          # 在 :5178 启动 Vite，用来改应用（旁边再开一个 npm run relay）
npm run tunnel       # 给真手机一个 https 地址（需要先装 cloudflared）
```

- **手机必须用 https。** 在普通 http 下，浏览器不让用摄像头、屏幕常亮和离线缓存。先 `npm start`，再 `npm run tunnel`，所有手机就拿到同一个 https 地址，进同一个房间。
- **每晚到场地当地时间 06:00 结束。** 用 `NIGHT_TZ=Australia/Brisbane npm start` 指定场地的时区，不指定就用中继所在机器的时区。
- **部署之前**，`npm run image-check` 不用 Docker 就能预演一遍 Docker 镜像，`npm run preflight` 会去问正在运行的中继，开门前是否准备好了。
- **CI** 在每次推送到 `main` 时跑 `npm test`，并编译手环固件，每次运行都留下固件供下载。
