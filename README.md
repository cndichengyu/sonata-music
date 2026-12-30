<p align="center">
  <img src="docs/images/icon.svg" width="96" height="96" alt="音乐 Sonata Music 图标" />
</p>

<h1 align="center">音乐 · Sonata Music</h1>

<p align="center">
  <strong>把无损与液态玻璃，装进每一段旋律。</strong><br/>
  在安卓端 1:1 复刻 Apple Music iOS 26 液态玻璃体验：六大音源自由切换、网易云/QQ音乐/酷狗音乐/汽水音乐官方直连登录、LRCLIB 免费自动歌词、Android 16 官方实况播放胶囊，纯净无广告。
</p>

<p align="center">
  <a href="https://cndichengyu.github.io/sonata-music/"><strong>🌐 访问官方网站</strong></a>
  &nbsp;·&nbsp;
  <a href="https://gh-proxy.org/https://github.com/cndichengyu/sonata-music/releases/download/v1.0.5/sonata-music-v1.0.5.apk"><strong>⚡ 国内高速下载 (v1.0.5)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/cndichengyu/sonata-music/releases"><strong>📦 全部版本</strong></a>
</p>

---

## 画面一览

<p align="center">
  <img src="docs/images/home_light.png" width="185" alt="主页 · iOS 26 液态玻璃" />
  <img src="docs/images/source_popover.png" width="185" alt="六大音乐源切换浮层" />
  <img src="docs/images/now_playing_cover.png" width="185" alt="沉浸全屏播放器" />
  <img src="docs/images/now_playing_lyrics.png" width="185" alt="GPU 高斯模糊实时歌词" />
</p>

<p align="center">
  <img src="docs/images/live_updates_shade.png" width="185" alt="Android 16/17 官方实况通知与 Media3 播控" />
  <img src="docs/images/playlist_detail.png" width="185" alt="封面取色歌单详情" />
  <img src="docs/images/netease_qr.png" width="185" alt="网易云官方二维码直登" />
  <img src="docs/images/kugou_qr.png" width="185" alt="酷狗音乐官方二维码直登" />
  <img src="docs/images/donate_coffee.png" width="185" alt="请开发者喝杯咖啡" />
</p>

## 核心特色

- **GPU 硬件级 iOS 26 Liquid Glass 与 120Hz 零掉帧**：Android 13+ 采用 AGSL `RuntimeShader` 光学折射 + 离屏渲染缓存 + 零重排滚动信号；页面滑动时底部迷你播放器与五标签悬浮玻璃栏自动形变为三胶囊，原生 120Hz 锁帧不掉帧。
- **六大音乐源自由切换（选中哪个用哪个）**：
  - **网易云音乐**：内置官方网页直登、官方二维码扫码登录与 Cookie 导入，零外部后端即可同步个人歌单、红心歌曲与每日推荐；
  - **QQ音乐**：和网易云一样支持零后端直连登录（QQ/微信网页直登、官方 QQ 扫码登录、Cookie 导入），自动同步「我喜欢」、自建与收藏歌单、双语歌词及无损/高音质播放流；
  - **酷狗音乐**：零后端支持酷狗 App 官方扫码登录（可保存二维码单机扫码）、官网网页登录与 token 导入，同步「我喜欢」、个人/收藏歌单与每日推荐；未登录也可同步 TOP500、飙升榜等官方榜单，官方签名搜索、按音质择优播放与同步歌词；
  - **汽水音乐**：免自建后端支持官方扫码登录（支持一键保存二维码）、抖音/汽水网页直登与 Cookie 导入，自动同步个人与收藏歌单、实时推荐发现流、公开搜歌、官方歌词及单曲/整歌单分享链接一键导入；
  - **飞牛音乐**：原生接入 Subsonic / Navidrome 与 fnOS 私有云 WebDAV 无损曲库；
  - **网盘音乐**：接入 AList / OpenList、通用 WebDAV 与阿里云盘，无损 FLAC/ALAC 直播。
- **免费开源自动歌词匹配引擎**：网盘、飞牛 NAS 或本机无歌词曲目自动检索开源 **LRCLIB** 与网易云公开词库并本地 SQLite 缓存，全屏支持滚动高斯模糊实时歌词、Apple Music Sing 伴唱调节及手动「换歌词」。
- **Android 16/17 官方 Live Updates 实况播放**：原生调用 `POST_PROMOTED_NOTIFICATIONS`、`Notification.ProgressStyle` 与 `setShortCriticalText`，在状态栏实况胶囊实时显示同步歌词与播放进度，联动 Media3 `MediaSessionService` 提供完整锁屏与下拉播控。
- **多节点 4 线程高速内置更新**：内置官网 + jsDelivr 双 CDN 容灾检查，下载时自动测速优选国内最快线路并开启 4 线程 HTTP Range 并发加速。

## 下载安装

官网与软件内置更新均支持**多节点自动测速 + 4 线程分片高速下载**，国内用户推荐优先使用下方高速加速线路：

- **[国内高速线路 1（推荐）](https://gh-proxy.org/https://github.com/cndichengyu/sonata-music/releases/download/v1.0.5/sonata-music-v1.0.5.apk)**
- **[国内高速线路 2](https://gh-proxy.com/https://github.com/cndichengyu/sonata-music/releases/download/v1.0.5/sonata-music-v1.0.5.apk)**
- **[国内高速线路 3](https://gh.ddlc.top/https://github.com/cndichengyu/sonata-music/releases/download/v1.0.5/sonata-music-v1.0.5.apk)**
- **[国内高速线路 4](https://git.yylx.win/https://github.com/cndichengyu/sonata-music/releases/download/v1.0.5/sonata-music-v1.0.5.apk)**
- **[香港加速线路](https://hk.gh-proxy.org/https://github.com/cndichengyu/sonata-music/releases/download/v1.0.5/sonata-music-v1.0.5.apk)**
- **[GitHub 官方直链 (sonata-music-v1.0.5.apk)](https://github.com/cndichengyu/sonata-music/releases/download/v1.0.5/sonata-music-v1.0.5.apk)** · [查看 Releases 页面](https://github.com/cndichengyu/sonata-music/releases/tag/v1.0.5)

> 本仓库为**闭源发布仓库**，仅托管官方网站、版本清单与正式编译安装包，不含应用源码。

## 请开发者喝杯咖啡 ☕

无广告、无 VIP 弹窗、无数据追踪。如果这款播放器让你更享受听歌，欢迎请开发者喝杯咖啡支持持续打磨：

<p align="center">
  <table>
    <tr>
      <td align="center" width="220">
        <img src="docs/images/qr_wechat.png" width="180" alt="微信支付" /><br/>
        <strong>微信支付</strong>
      </td>
      <td align="center" width="220">
        <img src="docs/images/qr_alipay.png" width="180" alt="支付宝" /><br/>
        <strong>支付宝</strong>
      </td>
    </tr>
  </table>
</p>

---

同系列作品：[备忘录 · Memo Notes](https://cndichengyu.github.io/memo-notes/) · [图书 · Folio Books](https://cndichengyu.github.io/folio-books/) · [地图 · Atlas Maps](https://cndichengyu.github.io/atlas-maps/) · [输入法 · iOS Keyboard](https://cndichengyu.github.io/ios-keyboard/) · [天气 · Atmos Weather](https://cndichengyu.github.io/atmos-weather/) · [播客 · Wave Podcasts](https://cndichengyu.github.io/wave-podcasts/)
