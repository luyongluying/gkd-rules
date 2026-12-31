# 清欢 · GKD 合并订阅（通用去广告 + 抖音短剧广告自动跳过）

这份订阅叫「**清欢**」（取自苏轼「人间有味是清欢」）。以 **oklazeno/gkd-subscription**（原「oklazeno的懒人GKD订阅」，1036 个应用）为主体，把 **Alone-show 的抖音短剧广告自动跳过** 规则并入抖音应用下。除新增的那一条抖音分组、订阅名（改为「清欢」）、作者字段（`author` 改为 `luyongluying`）与版本号（1 → 5）外，其余配置一字未改。另外把并入的短剧分组**移到抖音分组列表第 3 位**（开屏广告、局部广告之后，更新提示之前），方便找。**支持跳过的应用完整清单在文末第九节（共 1036 个应用 + 3 个全局组）。**

> 订阅 `id` 仍为 `72`，只是换了名字、作者署名、升了版本：老用户更新后原来各分组的开关状态会保留，不用重新配置。

---

## 一、订阅链接

**① 立刻可用（jsDelivr 固定版本标签 `@v5`，已实测解析出「清欢」v5，手机直接填这个）：**

```text
https://cdn.jsdelivr.net/gh/luyongluying/gkd-rules@v5/gkd.json5
```

**② 跟着仓库更新（gh-proxy 加速，实时返回 main 最新版）：**

```text
https://gh-proxy.com/https://raw.githubusercontent.com/luyongluying/gkd-rules/main/gkd.json5
```

**③ jsDelivr 跟随 main（备用；分支缓存可能滞后，改名/更新后没变化时改用 ① 或 ②）：**

```text
https://cdn.jsdelivr.net/gh/luyongluying/gkd-rules@main/gkd.json5
```

**仓库主页：**

```text
https://github.com/luyongluying/gkd-rules
```

> 说明：`raw.githubusercontent.com` 直链在国内多数网络下无法访问，已从推荐里去掉，不要再填那条。
> ① 的 `@v5` 是固定版本标签，内容锁定为清欢 v5，不会自动跨版本更新；想以后自动跟着更新用 ②（gh-proxy）。
> ② 若偶发下载超时，重试一次即可；③ 的 CDN 节点缓存刷新后同样是最新。

---

## 二、这份订阅里有什么

| 来源 | 内容 | 合并时是否改动 |
| --- | --- | --- |
| oklazeno/gkd-subscription（`id: 72`，源 `version: 1`） | 1036 个应用的规则、3 个全局组（开屏广告-全局等）、11 个分类 | 规则未改动，逐字段与源文件一致；仅订阅名改为「清欢」、`author` 改为 `luyongluying`、`version` 1 → 5 |
| Alone-show/gkd-douyin-playlet-ad-skip（`id: 20261207`，`version: 2`） | 抖音单条规则组「短剧/合集广告结束后自动滑动下一集」（2 条滑动规则） | 仅分组 `key` 由 `41` 改为 `1001`、并移到抖音分组第 3 位；规则字段与注释原样保留 |

**为什么只动了新增分组的 key：** 主订阅的抖音（`com.ss.android.ugc.aweme`）已经占用了分组 key `0`～`42`，其中 `41` 是「全屏广告-低价秒杀券弹窗」。两个分组同 key 会共用同一个开关状态、互相覆盖，所以把并入的分组改成空闲的 `1001`。这不会影响规则匹配和触发。

合并后抖音应用共有 **44 个分组**（原 43 个 + 新增 1 个），全部 key 无重复。

---

## 三、手机上怎么添加

1. 打开 **GKD** → 底部「**订阅**」；
2. 点右下角「**＋**」→「**添加订阅**」（或从剪贴板导入）；
3. 粘贴上面「**① 立刻可用（`@v5`）**」或「**② gh-proxy**」的链接 → 确定，等它下载并解析出「**清欢**」（小字 `luyongluying v5`）；
   - 之前用 `@main` 链接添加过、名字/版本没跟着变的，是 jsDelivr 分支缓存滞后：把原订阅删掉，改用 ① 或 ② 的链接重新添加即可，规则与开关状态按分组 key 保存，重新添加后照旧生效。
4. 在订阅列表里把这份订阅的开关打开（弹出耗电提示时点「仍然启用」）；
5. **把其他旧订阅关掉**：
   - 如果你之前装过 oklazeno 原版订阅：它和本订阅 `id` 相同，务必关闭或删除原版，只留这一份；
   - 如果装过 Alone-show 的「抖音短剧广告自动跳过」：规则已并入本订阅，重复开启会双倍触发，建议关掉。

---

## 四、抖音短剧规则怎么用

- 打开 **GKD → 应用 → 抖音**，分组列表从上往下第 3 个就是（开屏广告 → 局部广告 → 它 → 更新提示…）：

  **「短剧/合集广告结束后自动滑动下一集」**

- 这个分组的说明：短剧或合集广告出现「上滑/下滑继续观看短剧/合集」提示后，自动朝对应方向滑动，不用手动划到下一集。
- 它只在抖音短剧播放页（`PlayletVideoPlayActivity`）生效，包含 2 条规则：
  1. **①[上滑继续观看短剧/合集]**：匹配 `上滑继续观看短剧 / 上滑继续看短剧 / 上滑继续观看合集 / 上滑继续看合集`，从屏幕高度 70% 处滑到 30% 处（200ms）；
  2. **②[下滑继续观看合集/短剧]**：匹配 `下滑继续观看合集 / 下滑继续看合集 / 下滑继续观看短剧 / 下滑继续看短剧`，从屏幕高度 30% 处滑到 70% 处（200ms）；
- 分组参数：`actionCd: 1500`（同一段广告不会连滑两次）、`actionDelay: 200`（等提示条渲染完成）。
- 不想用时，把这一组右侧的开关关掉即可，主订阅原有的其他抖音规则不受影响。

> 提示：这一组沿用了源订阅的分组名，没有「分类-」前缀；在 GKD 里它是抖音分组列表的第 3 位（`key: 1001`），紧随「开屏广告」「局部广告」之后，不用再翻到底部找。

---

## 五、哪些开关要打开（GKD 正常工作的前提）

| 位置 | 要打开的项目 |
| --- | --- |
| GKD 首页 | 无障碍服务显示「正在运行」 |
| GKD 设置 | 常驻通知：开；后台保活：开 |
| 系统设置 → 应用管理 → GKD → 电池 | 无限制 / 不优化电池 |
| 系统设置 → 应用管理 → GKD | 允许自启动、允许后台运行 |
| GKD → 应用 → 抖音 | 「在此应用启用」开关打开 |
| GKD → 订阅 | 本订阅开关打开 |

---

## 六、怎么验证、不触发怎么办

1. 刷到广告或短剧提示条时，打开 **GKD → 触发记录**，看有没有命中「短剧/合集广告结束后自动滑动下一集」；
2. 若提示条出现却没滑动：先确认 GKD 的「在此应用启用」和该分组开关都是开的，再看无障碍是否仍在运行、电池是否被系统限制；
3. 有些广告是 App 强制读秒或自绘画面，无障碍读不到节点也拦不住手势，这种情况需要按实际画面补规则；
4. 抖音版本更新可能导致页面控件变化，届时需要重新抓快照调整 `matches`。

---

## 七、以后怎么更新

本订阅保留了两个来源的检查更新配置：

- `checkUpdateUrl: './gkd.version.json5'`（相对路径，会解析到本仓库的 [`gkd.version.json5`](./gkd.version.json5)，当前为 `{"id":72,"version":5}`）；
- `updateUrl` / `supportUri` 指向 Alone-show 原仓库。

更新步骤：改完 `gkd.json5` 后，把 `gkd.json5` 顶部的 `version` 和 `gkd.version.json5` 里的 `version` 一起加 1，再提交；手机 GKD 在订阅详情右上角时钟图标手动检查更新，或等自动检查。订阅名与 `id` 尽量不要再动，`id` 变了会被 GKD 当成一份新订阅、丢掉已有的开关状态。

---

## 八、仓库文件说明

| 文件 | 用途 |
| --- | --- |
| `gkd.json5` | **主订阅文件**（订阅名「清欢」，作者 `luyongluying`，`id: 72`，`version: 5`），填进 GKD 的就是这个链接 |
| `gkd.version.json5` | 版本检查文件，`{"id":72,"version":5}` |
| `README.md` | 本说明 |

---

## 九、支持跳过广告的应用清单（共 1036 个）

下表是订阅里带独立规则的应用（按应用名排序；重名的是不同包名的两个 App），「分组数」为该应用下的规则组数量。

> 除了下表，订阅里还有 3 个**全局规则组**不挑应用、对未列出的 App 也生效：开屏广告-全局（2 条规则）、更新提示-全局（1 条）、青少年模式-全局（1 条）。
>
> 抖音系列共 4 个包都有规则：**抖音** `com.ss.android.ugc.aweme`（44 组，含合并进来的短剧自动滑动）、**抖音** `com.ss.android.ugc.aweme.mobile`（3 组）、**抖音极速版** `com.ss.android.ugc.aweme.lite`（14 组）、**抖音精选** `com.ss.android.yumme.video`（2 组）。

| # | 应用 | 包名 | 分组数 |
| ---: | --- | --- | ---: |
| 1 | (三星)软件包安装程序 | `com.samsung.android.packageinstaller` | 2 |
| 2 | (小米)电子邮件 | `com.android.email` | 3 |
| 3 | (vivo)主题 | `com.bbk.theme` | 3 |
| 4 | 10000社区 | `dxwt.questionnaire.ui` | 1 |
| 5 | 115生活 | `com.ylmf.androidclient` | 2 |
| 6 | 123云盘 | `com.mfcloudcalculate.networkdisk` | 9 |
| 7 | 172号卡 | `com.canghai.haoka` | 1 |
| 8 | 19楼 | `com.nineteenlou.nineteenlou` | 1 |
| 9 | 1号会员店 | `com.thestore.main` | 1 |
| 10 | 2345天气王 | `com.tianqi2345` | 2 |
| 11 | 360家庭防火墙 | `com.qihoo.srouter.n300` | 1 |
| 12 | 360浏览器 | `com.qihoo.browser` | 1 |
| 13 | 360摄像机 | `com.qihoo.camera` | 3 |
| 14 | 360智慧生活 | `com.qihoo.smart` | 2 |
| 15 | 365时政 | `cn.net.shizheng.study` | 2 |
| 16 | 4399游戏盒 | `com.m4399.gamecenter` | 3 |
| 17 | 51CTO | `com.cto51.student` | 1 |
| 18 | 58同城 | `com.wuba` | 2 |
| 19 | 5EPlay | `com.fiveplay` | 3 |
| 20 | 777影视 | `com.changyou.app.qi` | 1 |
| 21 | 7天澳門統考 | `com.daysko.safp` | 5 |
| 22 | 99手游加速器 | `com.excean.na` | 2 |
| 23 | 阿里巴巴 | `com.alibaba.wireless` | 3 |
| 24 | 阿里云 | `com.alibaba.aliyun` | 3 |
| 25 | 阿里云盘 | `com.alicloud.databox` | 12 |
| 26 | 爱回收 | `aihuishou.aihuishouapp` | 2 |
| 27 | 爱其意 | `com.taitedi.hdd.ayi` | 2 |
| 28 | 爱奇艺 | `com.qiyi.video` | 9 |
| 29 | 爱奇艺极速版 | `com.qiyi.video.lite` | 1 |
| 30 | 爱奇艺体育 | `com.ssports.mobile.video` | 1 |
| 31 | 爱奇艺PAD | `com.qiyi.video.pad` | 2 |
| 32 | 爱企查 | `com.baidu.xin.aiqicha` | 4 |
| 33 | 爱山东 | `com.hanweb.android.sdzwfw.activity` | 1 |
| 34 | 爱听书 | `com.itingshu.hearbook` | 1 |
| 35 | 爱玩机工具箱 | `com.byyoung.setting` | 3 |
| 36 | 爱吾游戏宝盒 | `com.aiwu.market` | 1 |
| 37 | 爱壹帆 | `com.cqcsy.ifvod` | 1 |
| 38 | 安吉星 | `com.shanghaionstar` | 1 |
| 39 | 安全服务/小米手机管家 | `com.miui.securitycenter` | 11 |
| 40 | 安兔兔评测 | `com.antutu.ABenchMark` | 2 |
| 41 | 安小家 | `cn.luowice.anxiaojia` | 3 |
| 42 | 安心记加班 | `com.julanling.app` | 2 |
| 43 | 安心加速器 | `com.at.a552360580763717` | 1 |
| 44 | 安易加速器 | `com.giraffe` | 1 |
| 45 | 澳覓 | `com.mem.MacaoLife` | 4 |
| 46 | 巴哈姆特 | `tw.com.gamer.android.activecenter` | 1 |
| 47 | 霸天安云 | `com.generalcomp.batian` | 2 |
| 48 | 白描 | `com.uzero.baimiao` | 1 |
| 49 | 百变大侦探 | `com.mszmapp.detective` | 2 |
| 50 | 百词斩 | `com.jiongji.andriod.card` | 4 |
| 51 | 百度 | `com.baidu.searchbox` | 2 |
| 52 | 百度百科 | `com.baidu.baike` | 2 |
| 53 | 百度地图 | `com.baidu.BaiduMap` | 11 |
| 54 | 百度输入法 | `com.baidu.input` | 3 |
| 55 | 百度贴吧 | `com.baidu.tieba` | 18 |
| 56 | 百度网盘 | `com.baidu.netdisk` | 15 |
| 57 | 百度网盘-三星版本 | `com.baidu.netdisk.samsung` | 9 |
| 58 | 百分网游戏盒子 | `com.byfen.market` | 3 |
| 59 | 班级小管家 | `com.banjixiaoguanjia.app` | 2 |
| 60 | 半导小芯 | `com.binniu` | 1 |
| 61 | 薄荷健康 | `com.boohee.one` | 4 |
| 62 | 宝宝生活记录 | `com.bluemobile.flutterbabylife` | 2 |
| 63 | 宝宝树孕育 | `com.babytree.apps.pregnancy` | 5 |
| 64 | 北京一卡通 | `cn.com.bmac.nfc` | 2 |
| 65 | 倍思 | `com.baseus.intelligent` | 2 |
| 66 | 崩坏：星穹铁道 | `com.miHoYo.hkrpg` | 1 |
| 67 | 比亚迪王朝 | `com.byd.aeri.caranywhere` | 1 |
| 68 | 比翼多开 | `com.svm.hbyy` | 1 |
| 69 | 币安 | `com.binance.dev` | 1 |
| 70 | 必剪 | `com.bilibili.studio` | 2 |
| 71 | 哔哩哔哩 | `tv.danmaku.bili` | 41 |
| 72 | 哔哩哔哩漫画 | `com.bilibili.comic` | 1 |
| 73 | 哔哩哔哩HD | `tv.danmaku.bilibilihd` | 3 |
| 74 | 哔哩发评反诈 | `icu.freedomIntrovert.biliSendCommAntifraud` | 1 |
| 75 | 表盘自定义工具 | `tech.pingx.watchface` | 1 |
| 76 | 波点音乐 | `cn.wenyu.bodian` | 3 |
| 77 | 菠萝包轻小说 | `com.sfacg` | 4 |
| 78 | 不背单词 | `cn.com.langeasy.LangEasyLexis` | 4 |
| 79 | 不厌书法 | `com.buyanchuantong.buyanshufa` | 1 |
| 80 | 布丁扫描 | `com.wibo.bigbang.ocr` | 1 |
| 81 | 布蕾4K | `com.wn.app.bl` | 1 |
| 82 | 步道乐跑 | `com.lptiyu.tanke` | 1 |
| 83 | 财联社 | `com.lanjinger.choiassociatedpress` | 2 |
| 84 | 彩虹多多 | `com.ddyc.lotterytool` | 2 |
| 85 | 彩云天气 | `com.nowcasting.activity` | 8 |
| 86 | 菜鸟 | `com.cainiao.wireless` | 15 |
| 87 | 畅听FM | `io.microshow.fm` | 1 |
| 88 | 超级课程表 | `com.xtuone.android.syllabus` | 6 |
| 89 | 车来了 | `com.ygkj.chelaile.standard` | 7 |
| 90 | 车旺大卡 | `com.vehicles.activities` | 1 |
| 91 | 车学堂 | `cn.com.drivedu.chexuetang` | 1 |
| 92 | 车e兴 | `com.anshibo.activity` | 1 |
| 93 | 虫虫助手 | `com.lion.market` | 1 |
| 94 | 出口成章 | `com.sainti.eduread` | 1 |
| 95 | 初音社 | `mikuclub.app` | 1 |
| 96 | 楚税通 | `com.neusoft.tax` | 1 |
| 97 | 船员易综合服务平台 | `com.chuanyuanyi.zkcl` | 1 |
| 98 | 创维智慧云 | `com.skyworthdigital.picamera` | 1 |
| 99 | 春木漫画 | `com.galaxy.qbyd` | 1 |
| 100 | 春雨医生 | `me.chunyu.ChunyuDoctor` | 2 |
| 101 | 纯纯打码 | `me.drakeet.puremosaic` | 1 |
| 102 | 次元城动画 | `com.yaxisvip.pubgtool.iueg` | 2 |
| 103 | 次元城动画 | `net.duohuo.cyc` | 1 |
| 104 | 次元城动漫 | `com.jarworld.bleach.bvn.sjm.cyc` | 2 |
| 105 | 刺猬猫阅读 | `com.kuangxiangciweimao.novel` | 8 |
| 106 | 大茶肆 | `cisdom.com.bigteaapp` | 1 |
| 107 | 大连交通e出行 | `com.dlmetro.app` | 1 |
| 108 | 大麦 | `cn.damai` | 3 |
| 109 | 大师兄影视 | `com.suishenji.cdscc.hjapp` | 1 |
| 110 | 大师兄影视 | `com.zhiyin.qingdan.dashixiong` | 5 |
| 111 | 大淘客联盟 | `com.dataoke.union` | 3 |
| 112 | 大学搜题酱 | `com.zmzx.college.search` | 16 |
| 113 | 大姨妈 | `com.yoloho.dayima` | 2 |
| 114 | 大众点评 | `com.dianping.v1` | 8 |
| 115 | 呆萌价 | `com.lxkj.dmhw` | 1 |
| 116 | 到梦空间 | `com.jingcai.apps.qualitydev` | 1 |
| 117 | 倒计日 | `com.zhizhou.days` | 3 |
| 118 | 得间免费小说 | `com.chaozh.iReader.dj` | 7 |
| 119 | 得力e+ | `com.delicloud.app.smartoffice` | 1 |
| 120 | 得物 | `com.shizhuang.duapp` | 1 |
| 121 | 德施曼智能 | `com.dsm.secondlock` | 2 |
| 122 | 灯塔加速器 | `com.v2ray.bizer` | 1 |
| 123 | 滴宠生活 | `com.mxchip.petmarvel` | 3 |
| 124 | 滴滴车主 | `com.sdu.didi.gsui` | 1 |
| 125 | 滴滴出行 | `com.sdu.didi.psnger` | 6 |
| 126 | 嘀嗒出行 | `com.didapinche.booking` | 1 |
| 127 | 点心云 | `com.dianxinai.mobile` | 1 |
| 128 | 电池容量检测管理 | `com.zlfcapp.batterymanager` | 2 |
| 129 | 电话 | `com.android.incallui` | 2 |
| 130 | 店长直聘 | `com.hpbr.directhires` | 1 |
| 131 | 丁香园 | `cn.dxy.idxyer` | 16 |
| 132 | 叮当快药 | `com.ddsy.songyao` | 1 |
| 133 | 钉钉 | `com.alibaba.android.rimet` | 7 |
| 134 | 东方财富 | `com.eastmoney.android.berlin` | 3 |
| 135 | 东莞通 | `com.futurefleet.dongguantongbus.ui.dg` | 2 |
| 136 | 懂车帝 | `com.ss.android.auto` | 11 |
| 137 | 懂球帝 | `com.dongqiudi.news` | 8 |
| 138 | 动卡空间 | `com.citiccard.mobilebank` | 5 |
| 139 | 动漫共和国 | `com.mfhd.ygj.p3` | 1 |
| 140 | 动漫共和国 | `com.shizi.tool.p3` | 2 |
| 141 | 动漫之家 | `com.dmzj.manhua` | 3 |
| 142 | 动漫之家社区 | `com.dmzjsq.manhua` | 2 |
| 143 | 動畫瘋 | `tw.com.gamer.android.animad` | 2 |
| 144 | 抖省省 | `com.ss.android.ugc.lifeservices` | 1 |
| 145 | 抖音 | `com.ss.android.ugc.aweme` | 44 |
| 146 | 抖音 | `com.ss.android.ugc.aweme.mobile` | 3 |
| 147 | 抖音极速版 | `com.ss.android.ugc.aweme.lite` | 14 |
| 148 | 抖音精选 | `com.ss.android.yumme.video` | 2 |
| 149 | 斗鱼 | `air.tv.douyu.android` | 1 |
| 150 | 豆瓣 | `com.douban.frodo` | 13 |
| 151 | 豆包 | `com.larus.nova` | 1 |
| 152 | 毒霸姬 | `com.cf.dubaji` | 1 |
| 153 | 堆糖 | `com.duitang.main` | 4 |
| 154 | 多点 | `com.wm.dmall` | 4 |
| 155 | 多看 | `com.duokan.reader` | 7 |
| 156 | 多屏互动 | `com.tnscreen.main` | 2 |
| 157 | 多系统工具箱 | `com.example.ourom` | 1 |
| 158 | 饿了么 | `me.ele` | 12 |
| 159 | 鄂汇办 | `cn.cty.hbzw` | 1 |
| 160 | 儿歌多多 | `com.duoduo.child.story` | 1 |
| 161 | 二柄 | `com.diershoubing.erbing` | 2 |
| 162 | 发现精彩 | `com.cs_credit_bank` | 5 |
| 163 | 番茄免费小说 | `com.dragon.read` | 26 |
| 164 | 番茄音乐（原畅听音乐） | `com.xs.fm.lite` | 5 |
| 165 | 番喜视频 | `com.oidalmn.donrv` | 1 |
| 166 | 番喜视频 | `com.syjc.app` | 1 |
| 167 | 番喜视频 | `com.upxjwb.xrq` | 1 |
| 168 | 返利 | `com.fanli.android.apps` | 2 |
| 169 | 飞常准业内版 | `com.feeyo.vz.pro.cdm` | 1 |
| 170 | 飞客 | `com.ideal.flyerteacafes` | 3 |
| 171 | 飞猫管家 | `com.zy.flt_yishang` | 1 |
| 172 | 飞鸟听书 | `cn.ms.pages` | 2 |
| 173 | 飞书 | `com.ss.android.lark` | 3 |
| 174 | 飞韵听书 | `com.vo.icea` | 4 |
| 175 | 翡翠视频 | `com.feicui.vdhelper` | 2 |
| 176 | 纷玩岛 | `cn.com.livelab` | 2 |
| 177 | 粉笔 | `com.fenbi.android.servant` | 1 |
| 178 | 粉笔教师 | `com.fenbi.android.zhaojiao` | 1 |
| 179 | 丰巢 | `com.fcbox.hiveconsumer` | 2 |
| 180 | 丰巢管家 | `com.fcbox.hivebox` | 1 |
| 181 | 丰声 | `com.sfexpress.sfim` | 1 |
| 182 | 风筝影评 | `com.fzfengzheng.fzboyp` | 1 |
| 183 | 疯狂刷题 | `com.yaerxing.fkst` | 1 |
| 184 | 凤凰新闻 | `com.ifeng.news2` | 3 |
| 185 | 负一屏 | `com.hihonor.hiboard` | 1 |
| 186 | 富民银行 | `com.fbank.mobile` | 1 |
| 187 | 高德地图 | `com.autonavi.minimap` | 12 |
| 188 | 高佣联盟 | `com.shangfang.gylm` | 1 |
| 189 | 稿定设计 | `com.hlg.daydaytobusiness` | 1 |
| 190 | 个人图书馆 | `com.doc360.client` | 2 |
| 191 | 工程相机 | `com.xpx365.projphoto` | 3 |
| 192 | 公交实时定位 | `com.cdxzy.gjssdw` | 1 |
| 193 | 公考雷达 | `com.maidu.gkld` | 3 |
| 194 | 呱呱天气 | `com.qingwatq.weather` | 2 |
| 195 | 咕咚 | `com.codoon.gps` | 2 |
| 196 | 古诗文网 | `org.gushiwen.gushiwen` | 2 |
| 197 | 古文岛 | `com.guwendao.gwd` | 3 |
| 198 | 谷歌相册 | `com.google.android.apps.photos` | 5 |
| 199 | 观星 | `com.x.istar` | 2 |
| 200 | 光大银行 | `com.cebbank.mobile.cemb` | 4 |
| 201 | 光速虚拟机 | `com.vphonegaga.titan` | 2 |
| 202 | 广东税务 | `com.example.servyouappzhuhai` | 2 |
| 203 | 广发银行 | `com.cgbchina.xpt` | 6 |
| 204 | 国铁吉讯 | `com.crgt.ilife` | 2 |
| 205 | 果冻宝盒 | `com.guodongbaohe.app` | 1 |
| 206 | 哈啰 | `com.jingyao.easybike` | 12 |
| 207 | 哈啰顺风车 | `com.hellobike.hitch` | 2 |
| 208 | 海尔智家 | `com.haier.uhome.uplus` | 2 |
| 209 | 海南航空 | `com.rytong.hnair` | 2 |
| 210 | 海南一卡通 | `com.onecard.hainan` | 1 |
| 211 | 海鸥加速器 | `tool.seagull.v` | 3 |
| 212 | 海雀 | `com.alcidae.smarthome` | 2 |
| 213 | 海星体育 | `com.haixing.phonelive` | 1 |
| 214 | 韩小圈 | `com.babycloud.hanju` | 3 |
| 215 | 杭州公共交通 | `com.dtdream.publictransit` | 2 |
| 216 | 杭州市民卡 | `com.smk` | 2 |
| 217 | 杭州银行 | `cn.com.hzb.mobilebank.per` | 2 |
| 218 | 航旅纵横 | `com.umetrip.android.msky.app` | 5 |
| 219 | 好看视频 | `com.baidu.haokan` | 1 |
| 220 | 好游快爆 | `com.xmcy.hykb` | 3 |
| 221 | 和包 | `com.cmcc.hebao` | 1 |
| 222 | 和平营地 | `com.tencent.gamehelper.pg` | 1 |
| 223 | 河南农信 | `com.hnnx.pmbank` | 1 |
| 224 | 盒马 | `com.wudaokou.hippo` | 1 |
| 225 | 黑阈 | `me.piebridge.brevent` | 2 |
| 226 | 恒大智慧社区 | `com.hd.smartVillage` | 3 |
| 227 | 红果免费短剧 | `com.phoenix.read` | 3 |
| 228 | 红手指云手机 | `com.redfinger.app` | 2 |
| 229 | 猴子分身 | `cn.chuci.and.wkfenshen` | 1 |
| 230 | 虎扑 | `com.hupu.games` | 3 |
| 231 | 虎牙直播 | `com.duowan.kiwi` | 7 |
| 232 | 花瓣测速 | `com.huawei.genexcloud.speedtest` | 1 |
| 233 | 花小猪打车 | `com.huaxiaozhu.rider` | 2 |
| 234 | 华尔街见闻 | `com.wallstreetcn.news` | 3 |
| 235 | 华图在线 | `com.huatu.handheld_huatu` | 3 |
| 236 | 华为浏览器 | `com.huawei.browser` | 4 |
| 237 | 华为钱包 | `com.huawei.wallet` | 6 |
| 238 | 华为视频 | `com.huawei.himovie` | 2 |
| 239 | 华为天气 | `com.huawei.android.totemweather` | 4 |
| 240 | 华为音乐 | `com.android.mediacenter` | 5 |
| 241 | 华为音乐 | `com.huawei.music` | 10 |
| 242 | 华为应用市场 | `com.huawei.appmarket` | 8 |
| 243 | 华为阅读 | `com.huawei.hwread.dz` | 1 |
| 244 | 华为运动健康 | `com.huawei.health` | 12 |
| 245 | 华为主题 | `com.huawei.android.thememanager` | 14 |
| 246 | 华夏直通 | `com.huaxialink.app` | 2 |
| 247 | 欢律 | `com.heytap.headset` | 2 |
| 248 | 徽商银行 | `com.hsbank.mobilebank` | 2 |
| 249 | 汇率速查 | `com.zhima.currency` | 1 |
| 250 | 会计云课堂 | `com.dongao.kaoqian.phone` | 1 |
| 251 | 慧新易校 | `com.synjones.mobilegroup.ECampus` | 1 |
| 252 | 吉林行 | `com.pandabus.android.jilinxing` | 1 |
| 253 | 极光下载器 | `com.aurora_tec.downloader` | 1 |
| 254 | 加班 | `com.xishang.jihua` | 1 |
| 255 | 驾考宝典 | `com.handsgo.jiakao.android` | 5 |
| 256 | 驾校一点通 | `com.jxedt` | 3 |
| 257 | 煎蛋 | `com.danielstudio.app.wowtu` | 1 |
| 258 | 剪映 | `com.lemon.lv` | 4 |
| 259 | 简单搜索 | `com.baidu.searchcraft` | 1 |
| 260 | 简书 | `com.jianshu.haruki` | 3 |
| 261 | 简讯 | `com.tipsoon.android` | 2 |
| 262 | 匠多多师傅版 | `com.jdd.newjdd.app` | 3 |
| 263 | 交管12123 | `com.tmri.app.main` | 7 |
| 264 | 交互池 | `com.vivo.upslide` | 1 |
| 265 | 交通银行 | `com.bankcomm.Bankcomm` | 5 |
| 266 | 交易猫 | `com.jym.mall` | 1 |
| 267 | 街猫 | `com.hello.pet` | 1 |
| 268 | 解压专家 | `com.fileunzip.zxwknight` | 4 |
| 269 | 今日水印相机 | `camera.timestamp.mark.watermark` | 1 |
| 270 | 今日头条 | `com.ss.android.article.news` | 12 |
| 271 | 今日头条极速版 | `com.ss.android.article.lite` | 8 |
| 272 | 今日校园 | `com.wisedu.cpdaily` | 1 |
| 273 | 金山文档 | `cn.wps.yun` | 4 |
| 274 | 金十数据 | `com.jin10` | 5 |
| 275 | 京东 | `com.jingdong.app.mall` | 17 |
| 276 | 京东到家 | `com.jingdong.pdj` | 3 |
| 277 | 京东读书 | `com.jd.app.reader` | 5 |
| 278 | 京东金融 | `com.jd.jrapp` | 5 |
| 279 | 京东养车 | `com.jdcar.jch` | 2 |
| 280 | 京东云无线宝 | `com.jdcloud.mt.smartrouter` | 1 |
| 281 | 京粉 | `com.jd.jxj` | 1 |
| 282 | 京喜 | `com.jd.pingou` | 2 |
| 283 | 京喜特价 | `com.jd.jdlite` | 4 |
| 284 | 囧次元 | `com.llmm.huiyuanuxiang` | 1 |
| 285 | 囧次元 | `com.tingfeng.tool` | 1 |
| 286 | 囧次元 | `com.viva.note` | 4 |
| 287 | 橘汁 | `com.dasjkjfd.mgd` | 3 |
| 288 | 橘汁 | `com.lxf.snzlcgtzxyx` | 2 |
| 289 | 橘汁 | `com.tjjiangh.android` | 3 |
| 290 | 句子控 | `com.wordscon.axe` | 3 |
| 291 | 剧多多 | `com.juduoduo.app` | 1 |
| 292 | 剧兔 | `com.example.yr` | 1 |
| 293 | 开发助手 | `cn.trinea.android.developertools` | 1 |
| 294 | 看护家 | `com.nursinghome.monitor` | 1 |
| 295 | 看剧 | `com.bx.game.dgg` | 2 |
| 296 | 考试宝 | `com.kaoshibaodian.app` | 2 |
| 297 | 拷貝漫畫 | `com.copymanga.app` | 7 |
| 298 | 可可影视 | `com.keke.ysh1.tz08051h` | 2 |
| 299 | 可可影视 | `com.kk.ysk3.tz12063k` | 1 |
| 300 | 肯德基 | `com.yek.android.kfc.activitys` | 1 |
| 301 | 库街区 | `com.kurogame.kjq` | 3 |
| 302 | 酷安 | `com.coolapk.market` | 12 |
| 303 | 酷狗概念版 | `com.kugou.android.lite` | 10 |
| 304 | 酷狗音乐 | `com.kugou.android` | 9 |
| 305 | 酷我音乐 | `cn.kuwo.player` | 1 |
| 306 | 夸克浏览器 | `com.quark.browser` | 5 |
| 307 | 快对 | `com.kuaiduizuoye.scan` | 1 |
| 308 | 快看漫画 | `com.kuaikan.comic` | 3 |
| 309 | 快科技 | `com.kkeji.news.client` | 1 |
| 310 | 快连 VPN | `world.letsgo.booster.android.pro` | 2 |
| 311 | 快手 | `com.smile.gifmaker` | 7 |
| 312 | 快手极速版 | `com.kuaishou.nebula` | 10 |
| 313 | 快牙 | `com.dewmobile.kuaiya` | 2 |
| 314 | 垃圾清理 | `com.miui.cleanmaster` | 1 |
| 315 | 岚图汽车 | `com.voyah.fassistant` | 1 |
| 316 | 蓝岛 | `com.loyea.adnmb` | 2 |
| 317 | 懒懒视频 | `com.lanlanys.app` | 1 |
| 318 | 懒人听书 | `bubei.tingshu` | 2 |
| 319 | 乐橙 | `com.mm.android.lc` | 1 |
| 320 | 乐看视频 | `com.zhl.bmi` | 2 |
| 321 | 乐康守护 | `com.ecellsz.watch.guard` | 1 |
| 322 | 乐校通 | `client.android.yixiaotong` | 2 |
| 323 | 雷神加速器 | `com.nn.accelerator.box` | 3 |
| 324 | 栗子漫画 | `com.hbsclj.uth` | 2 |
| 325 | 联合早报 | `com.zb.sph.zaobaosingapore` | 2 |
| 326 | 联通视频彩铃 | `com.iflytek.womusicclient` | 1 |
| 327 | 联通云盘 | `com.chinaunicom.bol.cloudapp` | 1 |
| 328 | 联通智家 | `com.woapp.hebei` | 1 |
| 329 | 联想 | `com.lenovo.club.app` | 1 |
| 330 | 联想浏览器HD | `com.lenovo.browser.hd` | 3 |
| 331 | 联想应用中心 | `com.lenovo.leos.appstore` | 3 |
| 332 | 链工宝 | `com.hxak.liangongbao` | 1 |
| 333 | 两步路户外助手 | `com.lolaage.tbulu.tools` | 4 |
| 334 | 邻里邦 | `cn.timesneighborhood.app.c` | 1 |
| 335 | 临床决策 | `cn.dxy.clinmaster` | 5 |
| 336 | 临床指南 | `cn.medlive.guideline.android` | 3 |
| 337 | 聆听音乐 | `com.yfoo.listen` | 1 |
| 338 | 流光助手 | `com.liuguang.down` | 1 |
| 339 | 流舟文件 | `com.liuzho.file.explorer` | 1 |
| 340 | 六只脚 | `com.topgether.sixfoot` | 2 |
| 341 | 录音机 | `com.android.soundrecorder` | 1 |
| 342 | 绿洲 | `com.sina.oasis` | 2 |
| 343 | 麻雀省钱 | `com.maque.app` | 1 |
| 344 | 码上行 | `cn.com.thit.wxmetro` | 1 |
| 345 | 蚂蚁财富 | `com.antfortune.wealth` | 1 |
| 346 | 蚂蚁加速器 | `com.android.tnaant` | 2 |
| 347 | 埋堆堆 | `com.tvbc.maiduidui` | 1 |
| 348 | 买单吧 | `com.bankcomm.maidanba` | 2 |
| 349 | 麦当劳 | `com.mcdonalds.gma.cn` | 5 |
| 350 | 慢慢买 | `com.manmanbuy.bijia` | 3 |
| 351 | 漫画人极速版 | `com.jisu.manhua` | 1 |
| 352 | 漫天星 | `ltd.sky.okay.cn` | 1 |
| 353 | 芒果TV | `com.hunantv.imgo.activity` | 6 |
| 354 | 猫眼 | `com.sankuai.movie` | 2 |
| 355 | 每日赛车 | `com.romielf.mrsc` | 1 |
| 356 | 每日英语听力 | `com.eusoft.ting.en` | 1 |
| 357 | 每日瑜伽 | `com.dailyyoga.inc` | 2 |
| 358 | 美图秀秀 | `com.mt.mtxx.mtxx` | 3 |
| 359 | 美团 | `com.sankuai.meituan` | 16 |
| 360 | 美团外卖 | `com.sankuai.meituan.takeoutnew` | 5 |
| 361 | 美团众包 | `com.sankuai.meituan.dispatch.crowdsource` | 2 |
| 362 | 美柚 | `com.lingan.seeyou` | 1 |
| 363 | 美之图 | `com.mmzztt.app` | 1 |
| 364 | 萌妹 | `com.jc.avatar.mm` | 2 |
| 365 | 萌娘百科 | `org.moegirl.moegirlview` | 1 |
| 366 | 咪咕快游 | `cn.emagsoftware.gamehall` | 1 |
| 367 | 咪咕视频 | `com.cmcc.cmvideo` | 9 |
| 368 | 咪咕音乐 | `cmccwm.mobilemusic` | 1 |
| 369 | 米家 | `com.xiaomi.smarthome` | 5 |
| 370 | 米游社 | `com.mihoyo.hyperion` | 8 |
| 371 | 蜜雪冰城 | `com.mxbc.mxsa` | 1 |
| 372 | 蜜雪冰城鸿蒙版 | `com.mxbc.ohsa` | 2 |
| 373 | 蜜源 | `com.jf.my` | 4 |
| 374 | 喵次元 | `com.sjm.zhuanzhuan.mcy` | 1 |
| 375 | 喵喵折 | `com.henzanapp.miaomiaozhe` | 1 |
| 376 | 喵趣漫画 | `com.paokeji.yiqu` | 5 |
| 377 | 喵物次元 | `com.sjm.xiaodesecond.mw` | 1 |
| 378 | 民生银行 | `cn.com.cmbc.newmbank` | 2 |
| 379 | 摩点 | `com.modian.app` | 2 |
| 380 | 摩托邦 | `com.motoband` | 1 |
| 381 | 摩托范 | `com.jdd.motorfans` | 6 |
| 382 | 魔音MORIN | `com.feiyu.morin` | 3 |
| 383 | 默往 | `com.mostone.life` | 1 |
| 384 | 暮瑟 | `com.maxhom.weibu` | 8 |
| 385 | 南方航空 | `com.csair.mbp` | 3 |
| 386 | 南网在线 | `com.csg.palmhall` | 4 |
| 387 | 柠檬解析 | `com.xhgd.jx` | 1 |
| 388 | 柠檬听书 | `com.rocoplayer.app.nm` | 2 |
| 389 | 牛客 | `com.nowcoder.app.florida` | 1 |
| 390 | 牛牛视频 | `com.schunshang.bij.niuniu` | 1 |
| 391 | 欧乐影院 | `com.xiaohu.olevodmobile` | 1 |
| 392 | 胖乖生活 | `com.qiekj.user` | 4 |
| 393 | 澎湃新闻 | `com.wondertek.paper` | 2 |
| 394 | 皮皮搞笑 | `cn.xiaochuankeji.zuiyouLite` | 3 |
| 395 | 皮皮喵 | `com.gentle.ppcat` | 2 |
| 396 | 皮皮虾 | `com.sup.android.superb` | 9 |
| 397 | 拼多多 | `com.xunmeng.pinduoduo` | 37 |
| 398 | 浦大喜奔 | `com.spdbccc.app` | 3 |
| 399 | 浦发银行 | `cn.com.spdb.mobilebank.per` | 5 |
| 400 | 普益基金 | `com.pywm.fund` | 1 |
| 401 | 七猫免费小说 | `com.kmxs.reader` | 11 |
| 402 | 七鲜 | `com.xstore.sevenfresh` | 1 |
| 403 | 奇妙应用 | `com.magicalstory.AppStore` | 7 |
| 404 | 企查查 | `com.android.icredit` | 1 |
| 405 | 企业微信 | `com.tencent.wework` | 4 |
| 406 | 起点读书 | `com.qidian.QDReader` | 22 |
| 407 | 汽车之家 | `com.cubic.autohome` | 2 |
| 408 | 汽水音乐 | `com.luna.music` | 11 |
| 409 | 前程无忧51Job | `com.job.android` | 1 |
| 410 | 钱包 | `com.finshell.wallet` | 1 |
| 411 | 钱包 | `com.mipay.wallet` | 2 |
| 412 | 钱包 | `com.vivo.wallet` | 2 |
| 413 | 亲宝宝 | `com.dw.btime` | 5 |
| 414 | 亲邻开门 | `com.qinlin.edoor` | 4 |
| 415 | 青创网 | `com.m17qcc.mm` | 1 |
| 416 | 青岛公交查询 | `com.qingdaonews.bus` | 1 |
| 417 | 青藤之恋 | `com.wepie.ivy` | 1 |
| 418 | 氢离子 | `com.alihealth.llm.assistant` | 2 |
| 419 | 轻松阅 | `io.sbyd.app` | 1 |
| 420 | 蜻蜓点金 | `zhongxinjiantou.szkingdom.android.newphone` | 2 |
| 421 | 蜻蜓FM | `fm.qingting.qtradio` | 1 |
| 422 | 曲奇云盘 | `com.quqi.quqioffice` | 2 |
| 423 | 去哪儿旅行 | `com.Qunar` | 2 |
| 424 | 趣智校园 | `com.klcxkj.zqxy` | 2 |
| 425 | 全民泡泡超人 | `com.tencent.tmgp.kgame.ppcr` | 1 |
| 426 | 全民K歌 | `com.tencent.karaoke` | 3 |
| 427 | 全能计算器 | `com.jincheng.supercaculator` | 1 |
| 428 | 全球购骑士特权 | `com.black.unique` | 1 |
| 429 | 全球上网 | `com.miui.virtualsim` | 2 |
| 430 | 全球网测 | `com.cnspeedtest.globalspeed` | 2 |
| 431 | 全知识 | `com.allhistory.dls.marble` | 2 |
| 432 | 权限管理服务 | `com.lbe.security.miui` | 3 |
| 433 | 权限控制器 | `com.android.permissioncontroller` | 2 |
| 434 | 热剧猫 | `com.tuying.kuimg.rjm` | 2 |
| 435 | 人民日报 | `com.facetech.konking` | 2 |
| 436 | 人民日报 | `com.peopledailychina.activity` | 1 |
| 437 | 人民日报海外版 | `com.lcworld.haiwainet` | 1 |
| 438 | 人人视频 | `com.example.pptv` | 2 |
| 439 | 人卫 | `com.pmph.irenwei` | 1 |
| 440 | 荣耀快服务 | `com.hihonor.servicecenter` | 1 |
| 441 | 荣耀钱包 | `com.hihonor.wallet` | 3 |
| 442 | 荣耀亲选 | `cn.honor.qinxuan` | 2 |
| 443 | 荣耀商城 | `com.hihonor.vmall` | 3 |
| 444 | 荣耀天气 | `com.hihonor.android.totemweather` | 2 |
| 445 | 荣耀推送服务 | `com.hihonor.android.pushagent` | 1 |
| 446 | 荣耀音乐 | `com.hihonor.cloudmusic` | 2 |
| 447 | 荣耀应用市场 | `com.hihonor.appmarket` | 11 |
| 448 | 荣耀运动健康 | `com.hihonor.health` | 3 |
| 449 | 荣耀智慧空间 | `com.hihonor.magichome` | 5 |
| 450 | 软件包安装程序 | `com.android.packageinstaller` | 5 |
| 451 | 软件包安装程序 | `com.google.android.packageinstaller` | 2 |
| 452 | 瑞幸咖啡 | `com.lucky.luckyclient` | 4 |
| 453 | 三星商城 | `com.jv.samsungeshop` | 1 |
| 454 | 三星生活助手 | `com.samsung.android.app.sreminder` | 1 |
| 455 | 三星阅读 | `com.mci.smagazine` | 1 |
| 456 | 扫描全能王 | `com.intsig.camscanner` | 5 |
| 457 | 森空岛 | `com.hypergryph.skland` | 1 |
| 458 | 鲨鱼记账 | `com.shark.jizhang` | 3 |
| 459 | 山姆会员商店 | `cn.samsclub.app` | 6 |
| 460 | 山香网校 | `com.shanxiang.wangxiao` | 2 |
| 461 | 闪动校园 | `com.huachenjie.shandong_school` | 1 |
| 462 | 赏帮赚 | `com.yjhb.android.feibang` | 4 |
| 463 | 上海公交 | `com.sh.gj` | 2 |
| 464 | 上海农商银行 | `com.srcb.pmbank` | 2 |
| 465 | 上汽大众 | `com.svw.sc.mos` | 3 |
| 466 | 少年梦阅读 | `com.shaoniandream` | 1 |
| 467 | 设备信息 | `com.liuzh.deviceinfo` | 1 |
| 468 | 设置 | `com.android.settings` | 1 |
| 469 | 深(新)度搜索 | `com.bz.yilianlife.sd` | 1 |
| 470 | 什么值得买 | `com.smzdm.client.android` | 6 |
| 471 | 生活服务 | `com.huawei.lives` | 3 |
| 472 | 十六番旅行 | `com.fan.app` | 4 |
| 473 | 石墨文档 | `chuxin.shimo.shimowendang` | 1 |
| 474 | 识货 | `com.hupu.shihuo` | 5 |
| 475 | 实用大师 | `com.practical.master.toolsme` | 2 |
| 476 | 实用工具箱 | `com.hj119.sygjx` | 2 |
| 477 | 食卡卡 | `com.jk.fitness` | 3 |
| 478 | 视趣 | `com.sqsp.movie` | 1 |
| 479 | 手机电视高清直播 | `com.zbx.ct.tvzhibo` | 4 |
| 480 | 手机天猫 | `com.tmall.wireless` | 4 |
| 481 | 手机性能排行 | `com.nasoft.socmark` | 1 |
| 482 | 手机知网 | `com.cnki.client` | 1 |
| 483 | 兽耳助手 | `com.mimikko.mimikkoui` | 1 |
| 484 | 书法字典大全 | `com.zivn.cloudbrush3` | 1 |
| 485 | 书旗小说 | `com.shuqi.controller` | 6 |
| 486 | 数独 | `com.wedobest.shudu` | 1 |
| 487 | 数字人民币 | `cn.gov.pbc.dcep` | 1 |
| 488 | 水果派 | `com.oneshareclap.malaysian` | 1 |
| 489 | 水果派 | `com.ruYUVE.bgGRHf` | 1 |
| 490 | 水果派 | `com.simplesecurity.english` | 1 |
| 491 | 顺丰速运 | `com.sf.activity` | 4 |
| 492 | 顺易充 | `com.longshine.nanwang.electric.charge` | 2 |
| 493 | 四川航空 | `com.bw30.zsch` | 1 |
| 494 | 搜狗浏览器极速版 | `sogou.mobile.explorer` | 1 |
| 495 | 搜狗输入法 | `com.sohu.inputmethod.sogou` | 1 |
| 496 | 搜狐视频 | `com.sohu.sohuvideo` | 2 |
| 497 | 搜书大师 | `com.flyersoft.seekbooks` | 1 |
| 498 | 搜索 | `com.android.quicksearchbox` | 2 |
| 499 | 搜图神器 | `com.example.administrator.searchpicturetool` | 1 |
| 500 | 苏打校园 | `com.sodalife.sodax` | 1 |
| 501 | 素博影院 | `com.sobo.app` | 2 |
| 502 | 速搜视频 | `com.jiutian.jiutianapp.sss` | 1 |
| 503 | 速映影院 | `com.duoduo.cimoc.su` | 3 |
| 504 | 随便扫 | `com.jim.qrcode` | 2 |
| 505 | 随身行 | `com.wenhua.bamboo` | 2 |
| 506 | 随手记 | `com.mymoney` | 1 |
| 507 | 钛马星 | `com.tima.carnet.m.main` | 3 |
| 508 | 泰剧兔 | `com.viva.todo` | 1 |
| 509 | 探探 | `com.p1.mobile.putong` | 2 |
| 510 | 糖豆 | `com.bokecc.dance` | 4 |
| 511 | 糖心Vlog | `com.flutter3.ctangxin.vf0egg` | 4 |
| 512 | 滔滔对讲 | `com.kylindev.totalk` | 1 |
| 513 | 淘宝 | `com.taobao.taobao` | 25 |
| 514 | 淘宝Lite | `com.taobao.htao.android` | 2 |
| 515 | 淘粉吧 | `com.leixun.taofen8` | 1 |
| 516 | 淘票票 | `com.taobao.movie.android` | 1 |
| 517 | 淘特 | `com.taobao.litetao` | 3 |
| 518 | 特狗APP | `com.yunxiang.wuyu` | 4 |
| 519 | 腾讯动漫 | `com.qq.ac.android` | 3 |
| 520 | 腾讯会议 | `com.tencent.wemeet.app` | 4 |
| 521 | 腾讯视频 | `com.tencent.qqlive` | 13 |
| 522 | 腾讯手游加速器 | `com.tencent.cmocmna` | 2 |
| 523 | 腾讯体育 | `com.tencent.qqsports` | 2 |
| 524 | 腾讯微云 | `com.qq.qcloud` | 1 |
| 525 | 腾讯文档 | `com.tencent.docs` | 6 |
| 526 | 腾讯新闻 | `com.tencent.news` | 4 |
| 527 | 天府通 | `com.chinarainbow.tft` | 1 |
| 528 | 天空影视 | `com.miaoying.appmy` | 1 |
| 529 | 天猫精灵 | `com.alibaba.ailabs.tg` | 2 |
| 530 | 天猫校园 | `com.tmall.campus.and` | 4 |
| 531 | 天气 | `com.coloros.weather2` | 1 |
| 532 | 天天基金 | `com.eastmoney.android.fund` | 6 |
| 533 | 天天视频 | `com.myapp.app.xaoorti` | 1 |
| 534 | 天天跳绳 | `com.gkid.crazyrope` | 3 |
| 535 | 天翼生活 | `com.ataaw.tianyi` | 1 |
| 536 | 天翼云盘 | `com.cn21.ecloud` | 3 |
| 537 | 甜糖 | `com.tt.turbo` | 1 |
| 538 | 贴吧极速版 | `com.baidu.tieba_mini` | 2 |
| 539 | 贴吧一键签到大师 | `com.baidutieba.davy` | 1 |
| 540 | 铁路12306 | `com.chinarailway.globalticketing` | 2 |
| 541 | 铁路12306 | `com.MobileTicket` | 2 |
| 542 | 铁塔换电 | `com.chinatower.tthd` | 1 |
| 543 | 通通锁 | `com.tongtongsuo.app` | 1 |
| 544 | 通讯录与拨号 | `com.android.contacts` | 2 |
| 545 | 同程旅行 | `com.tongcheng.android` | 4 |
| 546 | 同花顺 | `com.hexin.plat.android` | 5 |
| 547 | 图凌 | `com.chan.cwallpaper` | 2 |
| 548 | 图图影视 | `com.jsguohua.youquanmall.tt` | 2 |
| 549 | 途虎养车 | `cn.TuHu.android` | 3 |
| 550 | 推栏 | `com.seasun.tech.woh.jx3companion` | 1 |
| 551 | 挖财记账 | `com.wacai365` | 3 |
| 552 | 歪麦霸王餐 | `com.waimaiii.waimaiii` | 4 |
| 553 | 外星人加速器 | `com.etalien.booster` | 1 |
| 554 | 完美世界电竞 | `com.pwrd.steam.esports` | 2 |
| 555 | 完美校园 | `com.newcapec.mobile.ncp` | 3 |
| 556 | 万能小组件 Top Widgets | `com.growing.topwidgets` | 2 |
| 557 | 万能遥控 | `com.duokan.phone.remotecontroller` | 4 |
| 558 | 万能钥匙 | `com.wifi.masterkey.lite` | 1 |
| 559 | 万年历 | `com.youloft.calendar` | 2 |
| 560 | 网飞猫 | `com.ncatC200000V260710.T000218` | 1 |
| 561 | 网络管理器 | `com.android.networkstack` | 1 |
| 562 | 网上国网 | `com.sgcc.wsgw.cn` | 3 |
| 563 | 网速管家极速版 | `cn.speedtest.lite` | 2 |
| 564 | 网心云 | `com.onethingcloud.android` | 3 |
| 565 | 网易大神 | `com.netease.gl` | 5 |
| 566 | 网易将军令 | `com.netease.mkey` | 2 |
| 567 | 网易新闻 | `com.netease.newsreader.activity` | 5 |
| 568 | 网易严选 | `com.netease.yanxuan` | 2 |
| 569 | 网易邮箱 | `com.netease.mobimail` | 3 |
| 570 | 网易邮箱大师 | `com.netease.mail` | 5 |
| 571 | 网易有道词典 | `com.youdao.dict` | 13 |
| 572 | 网易云音乐 | `com.netease.cloudmusic` | 13 |
| 573 | 网易云游戏 | `com.netease.android.cloudgame` | 3 |
| 574 | 微博 | `com.sina.weibo` | 25 |
| 575 | 微博极速版 | `com.sina.weibolite` | 5 |
| 576 | 微博轻享版 | `com.weico.international` | 3 |
| 577 | 微店 | `com.koudai.weidian.buyer` | 1 |
| 578 | 微拾 | `com.pleasure.trace_wechat` | 3 |
| 579 | 微视 | `com.tencent.weishi` | 1 |
| 580 | 微信 | `com.tencent.mm` | 52 |
| 581 | 微信读书 | `com.tencent.weread` | 3 |
| 582 | 微音乐 | `com.zhouyu.music` | 2 |
| 583 | 微众银行 | `com.webank.wemoney` | 1 |
| 584 | 维护大师 | `com.example.maintenancemaster` | 1 |
| 585 | 文件 | `com.android.documentsui` | 3 |
| 586 | 文心一言 | `com.baidu.newapp` | 1 |
| 587 | 问小白 | `com.yuanshi.wenxiaobai` | 1 |
| 588 | 问真八字排盘 | `com.wzwh.bzpaipan` | 1 |
| 589 | 我爱卡 | `com.woaika.kashen` | 2 |
| 590 | 我的荣耀 | `com.hihonor.phoneservice` | 3 |
| 591 | 我的听书 | `com.github.eprendre.tingshu` | 4 |
| 592 | 无界趣连 | `com.wujie.connect` | 1 |
| 593 | 无线魔盒 | `cn.com.ruijie.magicbox` | 1 |
| 594 | 无忧行 | `com.cmi.jegotrip` | 5 |
| 595 | 五寸方 | `com.hxzd.wcf` | 1 |
| 596 | 西瓜视频 | `com.ss.android.article.video` | 6 |
| 597 | 希望谷 | `com.xwg.cc` | 1 |
| 598 | 息壤阅读 | `com.readunion.ireader` | 1 |
| 599 | 稀饭动漫 | `com.xfani.app` | 2 |
| 600 | 稀土掘金 | `com.daimajia.gold` | 1 |
| 601 | 喜马拉雅 | `com.ximalaya.ting.android` | 21 |
| 602 | 喜马拉雅极速版 | `com.ximalaya.ting.lite` | 8 |
| 603 | 系统服务组件 | `com.miui.securityadd` | 3 |
| 604 | 系统更新 | `com.android.updater` | 4 |
| 605 | 系统界面 | `com.android.systemui` | 5 |
| 606 | 系统升级(VIVO) | `com.bbk.updater` | 1 |
| 607 | 系统桌面 | `com.android.launcher` | 1 |
| 608 | 下厨房 | `com.xiachufang` | 5 |
| 609 | 下载工具箱 | `com.wan.tools` | 3 |
| 610 | 下载管理 | `com.android.providers.downloads.ui` | 1 |
| 611 | 先锋鸟 | `com.xianfengniao.vanguardbird` | 2 |
| 612 | 闲鱼 | `com.taobao.idlefish` | 18 |
| 613 | 相册 | `com.coloros.gallery3d` | 3 |
| 614 | 湘潭出行 | `com.whpe.qrcode.hunan_xiangtan` | 1 |
| 615 | 向日葵远程控制 | `com.oray.sunlogin` | 8 |
| 616 | 小爱视觉 | `com.xiaomi.scanner` | 1 |
| 617 | 小爱音箱 | `com.xiaomi.mico` | 3 |
| 618 | 小白学习打印 | `com.xbxxhz.box` | 2 |
| 619 | 小包搜题 | `com.ixyzh.question` | 1 |
| 620 | 小步点 | `run.xbud.android` | 1 |
| 621 | 小蚕霸王餐 | `com.realtech.xiaocan` | 5 |
| 622 | 小度 | `com.baidu.duer.superapp` | 1 |
| 623 | 小鹅通 | `com.xiaoe.client` | 1 |
| 624 | 小恩爱 | `com.xiaoenai.app` | 3 |
| 625 | 小飞机网盘 | `com.xiaofeiji.app.disk` | 1 |
| 626 | 小黑盒 | `com.max.xiaoheihe` | 6 |
| 627 | 小红帽 | `com.didi.live.spring` | 1 |
| 628 | 小红书 | `com.xingin.xhs` | 20 |
| 629 | 小马模拟器 | `com.ponyemu.main` | 1 |
| 630 | 小卖部逆袭记 | `com.dz.xmbnxj` | 1 |
| 631 | 小美智能 | `com.vson.smarthome` | 1 |
| 632 | 小米耳机 | `com.mi.earphone` | 1 |
| 633 | 小米换机 | `com.miui.huanji` | 1 |
| 634 | 小米蓝牙扩展 (Bluetooth Extension) | `com.xiaomi.bluetooth` | 1 |
| 635 | 小米浏览器 | `com.android.browser` | 6 |
| 636 | 小米日历 | `com.android.calendar` | 1 |
| 637 | 小米商城 | `com.xiaomi.shop` | 5 |
| 638 | 小米社区 | `com.xiaomi.vipaccount` | 5 |
| 639 | 小米视频 | `com.miui.video` | 4 |
| 640 | 小米相册 | `com.miui.gallery` | 3 |
| 641 | 小米移动 | `com.xiaomi.mimobile` | 1 |
| 642 | 小米音乐 | `com.miui.player` | 14 |
| 643 | 小米应用商店 | `com.xiaomi.market` | 15 |
| 644 | 小米游戏服务 | `com.xiaomi.gamecenter.sdk.service` | 1 |
| 645 | 小米游戏中心 | `com.xiaomi.gamecenter` | 1 |
| 646 | 小米有品 | `com.xiaomi.youpin` | 4 |
| 647 | 小米云服务 | `com.miui.cloudservice` | 5 |
| 648 | 小米运动健康 | `com.mi.health` | 10 |
| 649 | 小米账号 | `com.xiaomi.account` | 1 |
| 650 | 小牛电动 | `com.niu.cloud` | 2 |
| 651 | 小牛加速器 | `com.craftvpn.craft` | 1 |
| 652 | 小柿子 | `com.sjmly.sjmtask.xsh` | 1 |
| 653 | 小特 | `com.xiaote` | 1 |
| 654 | 小天才 | `com.okii.watch.global` | 3 |
| 655 | 小天才 | `com.xtc.watch` | 4 |
| 656 | 小小优趣 | `com.ukids.client.phone` | 1 |
| 657 | 小熊油耗 | `com.firebear.androil` | 3 |
| 658 | 小熊有好货 | `com.xiaoxiongyhh` | 1 |
| 659 | 小依 | `com.sys.washmashine` | 2 |
| 660 | 小蚁摄像机 | `com.ants360.yicamera` | 4 |
| 661 | 小宇宙 | `app.podcast.cosmos` | 1 |
| 662 | 小猿口算 | `com.fenbi.android.leo` | 1 |
| 663 | 小猿搜题 | `com.fenbi.android.solar` | 3 |
| 664 | 小周便签 | `me.zhouzhuo810.zznote` | 1 |
| 665 | 小组件盒子 | `io.iftech.android.box` | 4 |
| 666 | 晓晓优选 | `moc.nauxuoyoaixoaix.www` | 1 |
| 667 | 携程旅行 | `ctrip.android.view` | 2 |
| 668 | 心动日常 | `com.youloft.icloser` | 3 |
| 669 | 新大师兄影视 | `com.erksd.qdmk.yxml.sousou` | 1 |
| 670 | 新睿桥牌 | `cn.net.dascom.xrbridge` | 1 |
| 671 | 新小财神影视 | `com.miaoying.appmy.cs` | 4 |
| 672 | 星空视频壁纸 | `yyc.xk` | 1 |
| 673 | 星星充电 | `com.wanbangauto.chargepile` | 2 |
| 674 | 星芽免费短剧 | `com.jz.xydj` | 1 |
| 675 | 星野 | `com.xingye.app` | 2 |
| 676 | 星影视频 | `cn.nlyuming.duanju.ting` | 1 |
| 677 | 星影视频 | `cn.ylkj.xingying` | 1 |
| 678 | 星影视频 | `com.xsj.app` | 3 |
| 679 | 醒图 | `com.xt.retouch` | 2 |
| 680 | 熊猫外卖 | `com.hungrypanda.waimai` | 1 |
| 681 | 秀动 | `com.showstartfans.activity` | 1 |
| 682 | 学习强国 | `cn.xuexi.android` | 2 |
| 683 | 学习通 | `com.chaoxing.mobile` | 7 |
| 684 | 学小易 | `com.xuexiaoyi.xxy` | 4 |
| 685 | 雪球 | `com.xueqiu.android` | 4 |
| 686 | 雪球基金 | `com.xueqiu.fund` | 1 |
| 687 | 迅雷 | `com.xunlei.downloadprovider` | 10 |
| 688 | 迅游手游加速器 | `cn.wsds.gamemaster` | 2 |
| 689 | 雅迪智行 | `com.yadea.smartmoto` | 1 |
| 690 | 烟花动漫 | `com.viva.timeplan.p5` | 1 |
| 691 | 央视频 | `com.cctv.yangshipin.app.androidp` | 5 |
| 692 | 央视体育 | `com.cctv.cctv5ultimate` | 2 |
| 693 | 央视新闻 | `cn.cntvnews` | 2 |
| 694 | 一个木函 | `com.One.WoodenLetter` | 2 |
| 695 | 一刻相册 | `com.baidu.youavideo` | 16 |
| 696 | 一起来涂色 | `com.xingluo.allcolor` | 1 |
| 697 | 一淘 | `com.taobao.etao` | 3 |
| 698 | 医考帮 | `com.yikaobang.yixue` | 4 |
| 699 | 移动爱家 | `com.cmri.universalapp` | 3 |
| 700 | 亿通行 | `enfc.metro` | 1 |
| 701 | 易捷加油 | `cn.com.hkgt.gasapp` | 3 |
| 702 | 易快报 | `com.hose.ekuaibao` | 1 |
| 703 | 易视看 | `com.lieju.lws.escanu` | 3 |
| 704 | 易校园 | `cn.com.yunma.school.app` | 5 |
| 705 | 翼支付 | `com.chinatelecom.bestpayclient` | 5 |
| 706 | 音乐 | `com.heytap.music` | 2 |
| 707 | 音乐 | `com.tencent.qqmusiclite.universal` | 1 |
| 708 | 应用包管理组件 | `com.miui.packageinstaller` | 9 |
| 709 | 应用宝 | `com.tencent.android.qqdownloader` | 2 |
| 710 | 应用汇 | `com.yingyonghui.market` | 2 |
| 711 | 应用商店 | `com.sec.android.app.samsungapps` | 4 |
| 712 | 应用中心 | `zte.com.market` | 1 |
| 713 | 萤石云视频 | `com.videogo` | 4 |
| 714 | 影视 | `com.fongmi.android.tv` | 1 |
| 715 | 影视仓 | `com.movie.store` | 2 |
| 716 | 影视大全 | `com.le123.ysdq` | 2 |
| 717 | 影视工场 | `com.flttrade.flt1064trade.gong` | 1 |
| 718 | 永辉生活 | `cn.yonghui.hyd` | 2 |
| 719 | 用药参考 | `com.ky.medical.reference` | 2 |
| 720 | 用药助手 | `cn.dxy.medicinehelper` | 8 |
| 721 | 优酷视频 | `com.youku.phone` | 5 |
| 722 | 优衣库 | `com.yek.android.uniqlo` | 2 |
| 723 | 悠洗 | `com.zhishan.washer` | 1 |
| 724 | 邮储银行 | `com.yitong.mbank.psbc` | 6 |
| 725 | 游民星空 | `com.gamersky` | 4 |
| 726 | 有道翻译官 | `com.youdao.translator` | 2 |
| 727 | 有道云笔记 | `com.youdao.note` | 2 |
| 728 | 有鱼生活 | `com.example.youxyouy` | 5 |
| 729 | 鱼泡网 | `io.dcloud.H576E6CC7` | 2 |
| 730 | 雨见 | `com.yujian.ResideMenuDemo` | 1 |
| 731 | 语雀 | `com.yuque.mobile.android.app` | 4 |
| 732 | 元道经纬相机 | `com.ydtx.camera` | 1 |
| 733 | 远程协助 | `com.vivo.remoteassistant` | 1 |
| 734 | 悦通行 | `com.wwwscn.yuexingbao` | 2 |
| 735 | 悦享校园 | `com.klcxkj.zqxy_kaihe` | 2 |
| 736 | 阅读 | `com.heytap.reader` | 6 |
| 737 | 越牛新闻 | `com.cmstop.shaoxing` | 1 |
| 738 | 云·绝区零 | `com.miHoYo.cloudgames.Nap` | 1 |
| 739 | 云·星穹铁道 | `com.miHoYo.cloudgames.hkrpg` | 2 |
| 740 | 云·原神 | `com.miHoYo.cloudgames.ys` | 3 |
| 741 | 云班课 | `com.mosoink.teach` | 3 |
| 742 | 云服务 | `com.heytap.cloud` | 1 |
| 743 | 云空间 | `com.huawei.hidisk` | 1 |
| 744 | 云闪付 | `com.unionpay` | 13 |
| 745 | 云视通 | `com.jovetech.CloudSee.temp` | 2 |
| 746 | 云听 | `com.shinyv.cnr` | 2 |
| 747 | 云蚁物联 | `com.yunyi.smartcamera` | 3 |
| 748 | 云运动 | `com.yunzhi.tiyu` | 1 |
| 749 | 运动世界 | `com.zjwh.android_wh_physicalfitness` | 12 |
| 750 | 湛庐阅读 | `com.cheersedu.app` | 1 |
| 751 | 章鱼记账 | `com.shengjue.cashbook` | 1 |
| 752 | 涨乐财富通 | `com.lphtsccft` | 4 |
| 753 | 掌上穿越火线 | `com.tencent.qt.sns` | 2 |
| 754 | 掌上道聚城 | `com.tencent.djcity` | 4 |
| 755 | 掌上公交 | `com.mygolbs.mybus` | 7 |
| 756 | 掌上生活 | `com.cmbchina.ccd.pluto.cmbActivity` | 6 |
| 757 | 掌上英雄联盟 | `com.tencent.qt.qtl` | 3 |
| 758 | 掌通家园 | `com.seebaby` | 4 |
| 759 | 掌医课堂 | `com.zgnet.eClass` | 2 |
| 760 | 掌阅 | `com.chaozh.iReaderFree` | 2 |
| 761 | 招商银行 | `cmb.pb` | 5 |
| 762 | 找靓机 | `com.huodao.hdphone` | 2 |
| 763 | 浙里办 | `com.hanweb.android.zhejiang.activity` | 1 |
| 764 | 浙商银行 | `com.czbank.mbank` | 3 |
| 765 | 真不卡 | `com.xiaolan.tv.chat` | 4 |
| 766 | 正气 | `com.zhengnengliang.precepts` | 3 |
| 767 | 支付宝 | `com.eg.android.AlipayGphone` | 34 |
| 768 | 芝麻粒 | `pansong291.xposed.quickenergy.repair` | 1 |
| 769 | 芝麻粒 | `tkaxv7s.xposed.sesame` | 1 |
| 770 | 芝士漫画 | `com.ping.cimoc` | 2 |
| 771 | 知到 | `com.able.wisdomtree` | 4 |
| 772 | 知乎 | `com.zhihu.android` | 24 |
| 773 | 知乎极速版 | `com.zhihu.android.lite` | 1 |
| 774 | 知天气 | `com.pcs.knowing_weather` | 2 |
| 775 | 知网文化 | `com.cnki.view` | 1 |
| 776 | 直播吧 | `android.zhibo8` | 4 |
| 777 | 志愿汇 | `com.zzw.october` | 6 |
| 778 | 智慧北航 | `cn.edu.buaa.wxwork` | 1 |
| 779 | 智慧人社 | `com.powersi.zhrs` | 1 |
| 780 | 智慧生活 | `com.huawei.smarthome` | 1 |
| 781 | 智慧树 | `com.hyww.wisdomtree` | 2 |
| 782 | 智慧树家长端 | `com.zhx.wisdomtree` | 2 |
| 783 | 智慧搜索 | `com.huawei.search` | 3 |
| 784 | 智慧笑联 | `com.xiaolian.prometheus` | 2 |
| 785 | 智联招聘 | `com.zhaopin.social` | 6 |
| 786 | 智能服务 | `com.miui.systemAdSolution` | 3 |
| 787 | 智谱 | `com.crirp.zhipu` | 2 |
| 788 | 智校乐 | `com.hnjiajie.zhixiaole` | 1 |
| 789 | 智行火车票 | `com.yipiao` | 1 |
| 790 | 中关村在线 | `com.zol.android` | 1 |
| 791 | 中国电信 | `com.ct.client` | 14 |
| 792 | 中国工商银行 | `com.icbc` | 6 |
| 793 | 中国广电 | `com.ai.obc.cbn.app` | 1 |
| 794 | 中国建设银行 | `com.chinamworld.main` | 5 |
| 795 | 中国军号 | `cn.mil.junhao` | 4 |
| 796 | 中国联通 | `com.sinovatech.unicom.ui` | 7 |
| 797 | 中国农业银行 | `com.android.bankabc` | 4 |
| 798 | 中国人保 | `com.cloudpower.netsale.activity` | 1 |
| 799 | 中国移动 | `com.greenpoint.android.mc10086.activity` | 14 |
| 800 | 中国移动河南 | `com.xinhang.mobileclient` | 3 |
| 801 | 中国移动江苏 | `com.jsmcc` | 2 |
| 802 | 中国移动云盘 | `com.chinamobile.mcloud` | 5 |
| 803 | 中国银行 | `com.chinamworld.bocmbci` | 3 |
| 804 | 中国邮政 | `com.wisentsoft.chinapost.android` | 1 |
| 805 | 中信银行 | `com.ecitic.bank.mobile` | 6 |
| 806 | 中羽在线 | `com.badmintoncn.bbs` | 1 |
| 807 | 主题 | `com.hihonor.android.thememanager` | 2 |
| 808 | 主题壁纸 | `com.android.thememanager` | 5 |
| 809 | 主题商店 | `com.heytap.themestore` | 1 |
| 810 | 住理生活 | `com.whxinna.userplatform` | 2 |
| 811 | 转转 | `com.wuba.zhuanzhuan` | 3 |
| 812 | 追剧达人 | `com.sjm.luobo` | 2 |
| 813 | 追剧达人 | `com.whale.whaleshop.ced` | 1 |
| 814 | 追剧喵 | `com.bide.haoyoukan.buhaokan.kanbukan.hiiik` | 2 |
| 815 | 追漫大全 | `com.mj.mjyd` | 2 |
| 816 | 淄博出行 | `com.pandabus.android.zb` | 2 |
| 817 | 子腾园 | `com.zmsoft.forwatch` | 1 |
| 818 | 自动点击器 | `com.zidongdianji` | 3 |
| 819 | 自考笔果题库 | `com.dep.biguo` | 4 |
| 820 | 自如 | `com.ziroom.ziroomcustomer` | 2 |
| 821 | 最右 | `cn.xiaochuankeji.tieba` | 7 |
| 822 | 最准天气 | `com.doudoubird.weather` | 1 |
| 823 | 作业帮 | `com.baidu.homework` | 1 |
| 824 | 作业帮家长版 | `com.zuoyebang.knowledge` | 3 |
| 825 | 作业精灵 | `com.pcncn.jj` | 1 |
| 826 | AB DM | `com.abdownloadmanager` | 1 |
| 827 | AC匿名版 | `com.dfsly.bbs` | 2 |
| 828 | AcFun | `tv.acfundanmaku.video` | 1 |
| 829 | AdGuard | `com.adguard.android` | 1 |
| 830 | AfuseKt | `com.attempt.afusekt` | 1 |
| 831 | AH视频 | `com.chunqiu.ah` | 6 |
| 832 | AK加速器 | `com.akspeed.jiasuqi.gameboost` | 1 |
| 833 | AlgerMusicPlayer | `com.algermusic.app` | 1 |
| 834 | Android 系统 | `android` | 2 |
| 835 | Android 系统文件选择器 | `com.google.android.documentsui` | 1 |
| 836 | APKPure | `com.apkpure.aegon` | 9 |
| 837 | AppShare | `info.muge.appshare` | 10 |
| 838 | Authenticator | `com.azure.authenticator` | 1 |
| 839 | Battery Guru | `com.paget96.batteryguru` | 2 |
| 840 | bilibili | `com.bilibili.app.in` | 10 |
| 841 | Bitcoin Mining | `bitcoin.minning.com` | 1 |
| 842 | biubiu加速器 | `com.njh.biubiu` | 2 |
| 843 | Blued | `com.soft.blued` | 4 |
| 844 | Blued极速版 | `com.danlan.xiaolan` | 1 |
| 845 | BOSS直聘 | `com.hpbr.bosszhipin` | 2 |
| 846 | BUFF | `com.netease.buff` | 1 |
| 847 | C语言编译器 | `coding.yu.ccompiler.new` | 1 |
| 848 | CamHipro | `com.hichip.campro` | 1 |
| 849 | Canta | `io.github.samolego.canta` | 1 |
| 850 | CC加速器 | `cn.ccspeed` | 1 |
| 851 | Cellular-Z | `make.more.r2d2.cellular_z` | 2 |
| 852 | CFMOTO | `com.lxt.cfmoto` | 2 |
| 853 | ChatGPT | `com.openai.chatgpt` | 7 |
| 854 | Chrome | `com.android.chrome` | 1 |
| 855 | Cimoc | `com.cimoc.haleydu` | 1 |
| 856 | Clash Meta for Android | `com.github.metacubex.clash.meta` | 2 |
| 857 | CliCli动漫 | `com.viva.time_todo` | 1 |
| 858 | Clock | `com.android.BBKClock` | 1 |
| 859 | Clousx6 | `com.example.robortx.clousx6F` | 1 |
| 860 | ClrvAI | `com.panaceasoft.pswallpaper` | 1 |
| 861 | CSDN | `net.csdn.csdnplus` | 9 |
| 862 | CTM Buddy | `com.ctm` | 3 |
| 863 | cTrader | `com.spotware.ct` | 1 |
| 864 | Cubox | `pro.cubox.androidapp` | 1 |
| 865 | DeepSeek | `com.deepseek.chat` | 3 |
| 866 | Dislike | `com.xiangzi.dislikecn` | 1 |
| 867 | Duolingo | `com.duolingo` | 1 |
| 868 | e充电 | `com.sgcc.evs.echarge` | 1 |
| 869 | e高速 | `com.sdhs.easy.high.road` | 2 |
| 870 | E听说中学 | `com.ets100.secondary` | 1 |
| 871 | e通卡 | `com.citywithincity.ecard` | 1 |
| 872 | EASI | `com.easi.customer` | 1 |
| 873 | ECOVACS HOME | `com.eco.global.app` | 1 |
| 874 | Edge | `com.microsoft.emmx` | 8 |
| 875 | EMobile7 | `com.weaver.emobile7` | 1 |
| 876 | ES文件浏览器 | `com.estrongs.android.pop` | 3 |
| 877 | ETC车宝 | `com.uroad.carclub` | 2 |
| 878 | Extinguish | `own.moderpach.extinguish` | 1 |
| 879 | Eyeplus | `com.closeli.ipc` | 2 |
| 880 | Fa米家 | `com.x2era.xcloud.app` | 2 |
| 881 | Facebook | `com.facebook.katana` | 1 |
| 882 | Fantuan Delivery | `com.ca.fantuan.customer` | 4 |
| 883 | fiil+ | `com.fengeek.f002` | 1 |
| 884 | Fing | `com.overlook.android.fing` | 1 |
| 885 | FlClash | `com.follow.clash` | 1 |
| 886 | flomo浮墨笔记 | `com.flomo.app` | 2 |
| 887 | FlowMark | `com.fewwind.flowmark` | 1 |
| 888 | Gemini | `com.google.android.apps.bard` | 1 |
| 889 | GitHub | `com.github.android` | 2 |
| 890 | GKD | `li.songe.gkd` | 1 |
| 891 | Gmail | `com.google.android.gm` | 2 |
| 892 | Go-Goal | `com.zyyx.gogoalorg` | 1 |
| 893 | GoFun出行 | `com.gvsoft.gofun` | 2 |
| 894 | Google | `com.google.android.googlequicksearchbox` | 4 |
| 895 | Google Play 服务 | `com.google.android.gms` | 1 |
| 896 | Google Play 商店 | `com.android.vending` | 7 |
| 897 | Google翻译 | `com.google.android.apps.translate` | 1 |
| 898 | GPS工具箱 | `com.leduoworks.gpstoolbox` | 1 |
| 899 | Grok | `ai.x.grok` | 2 |
| 900 | Gspace | `com.gspace.android` | 2 |
| 901 | HMS Core | `com.huawei.hwid` | 2 |
| 902 | Hydro Coach | `com.codium.hydrocoach` | 1 |
| 903 | HypeRate | `io.hyperate.hyperateandroid` | 1 |
| 904 | i 视频 | `com.android.VideoPlayer` | 1 |
| 905 | i茅台 | `com.moutai.mall` | 3 |
| 906 | i深圳 | `com.pingan.smt` | 1 |
| 907 | icash Pay | `tw.com.icash.a.icashpay` | 1 |
| 908 | iGPSPORT | `com.igpsport.igpsportandroid` | 1 |
| 909 | Instagram | `com.instagram.android` | 2 |
| 910 | InstallerX | `com.rosan.installer.x` | 1 |
| 911 | InstallerX Revived | `com.rosan.installer.x.revived` | 1 |
| 912 | IT之家 | `com.ruanmei.ithome` | 5 |
| 913 | JavDB | `xxx.pornhub.fuck` | 1 |
| 914 | JMComic2 | `com.jiaohua_browser` | 4 |
| 915 | JMComic3 | `com.example.app` | 1 |
| 916 | Jump | `com.vgjump.jump` | 2 |
| 917 | kds宽带山 | `net.pchome.kds` | 2 |
| 918 | Keep | `com.gotokeep.keep` | 9 |
| 919 | Kimi | `com.moonshot.kimichat` | 2 |
| 920 | KMB . LWB | `com.kmb.app1933` | 1 |
| 921 | Lanerc | `com.clggjv.xcjfmd.ffo` | 2 |
| 922 | LIBVIO | `lab.vie.two` | 2 |
| 923 | LINE | `jp.naver.line.android` | 1 |
| 924 | LocalSend | `org.localsend.localsend_app` | 1 |
| 925 | LOFTER | `com.lofter.android` | 1 |
| 926 | Luka阅读养成 | `ai.ling.luka.app` | 1 |
| 927 | mFood | `com.m.mfood` | 2 |
| 928 | MINO 4K | `com.qjy.youqulife.io` | 1 |
| 929 | Molly Tea | `com.chowbus.branded.molly` | 1 |
| 930 | MT管理器 | `bin.mt.plus` | 2 |
| 931 | MT管理器Pro | `bin.mt.plus.canary` | 1 |
| 932 | Mubeat | `com.vlending.apps.mubeat` | 1 |
| 933 | MX 播放器 | `com.mxtech.videoplayer.ad` | 1 |
| 934 | MyComic | `com.qc.mycomic` | 1 |
| 935 | MyTherapy | `eu.smartpatient.mytherapy` | 4 |
| 936 | Nekogram | `tw.nekomimi.nekogram` | 1 |
| 937 | NGA玩家社区 | `gov.pianzong.androidnga` | 8 |
| 938 | Nico | `com.superrhino.rarering` | 1 |
| 939 | NP管理器 | `com.wn.app.np` | 1 |
| 940 | NP管理器 | `npgl.jsitcx.xlpqi` | 4 |
| 941 | OmoFun | `com.banshenghuo.mobile.ofdm` | 2 |
| 942 | OmoFun | `com.xifeng.fun` | 2 |
| 943 | OMOFUN | `com.cyl.musiccy.ou` | 4 |
| 944 | OMOFUN | `com.ksf.yyx` | 4 |
| 945 | OnStream | `com.maertsno.m` | 1 |
| 946 | Oopz | `com.weilaishanhai.oopz` | 1 |
| 947 | OPENPOINT | `tw.net.pic.m.openpoint` | 2 |
| 948 | OPPO 健康 | `com.heytap.health` | 6 |
| 949 | OPPO/一加应用安装器 | `com.oplus.appdetail` | 3 |
| 950 | OPPO软件商店 | `com.heytap.market` | 4 |
| 951 | OPPO商城 | `com.oppo.store` | 2 |
| 952 | OPPO手机管家 | `com.coloros.phonemanager` | 4 |
| 953 | OurPlay | `com.excean.gspace` | 2 |
| 954 | OurPlay加速器 | `com.excean.splay` | 1 |
| 955 | Outlook | `com.microsoft.office.outlook` | 1 |
| 956 | Photoshop Express | `com.adobe.psmobile` | 1 |
| 957 | PicACG | `com.picacomic.fregata` | 7 |
| 958 | PICO | `com.picovr.assistantphone` | 1 |
| 959 | PiliPlus | `com.example.piliplus` | 1 |
| 960 | Play Integrity API Checker | `gr.nikolasspyr.integritycheck` | 1 |
| 961 | PokeHub | `com.mi.poketrade` | 2 |
| 962 | PU口袋校园 | `com.xyhui` | 6 |
| 963 | QCY | `com.qcymall.earphonesetup` | 2 |
| 964 | QQ | `com.tencent.mobileqq` | 38 |
| 965 | QQ浏览器 | `com.tencent.mtt` | 5 |
| 966 | QQ音乐 | `com.tencent.qqmusic` | 12 |
| 967 | QQ音乐车机版 | `com.tencent.qqmusiccar` | 1 |
| 968 | QQ邮箱 | `com.tencent.androidqqmail` | 5 |
| 969 | QQ阅读 | `com.qq.reader` | 5 |
| 970 | Quetta | `net.quetta.browser` | 2 |
| 971 | QuickEdit | `com.rhmsoft.edit` | 1 |
| 972 | Quora | `com.quora.android` | 1 |
| 973 | RAR | `com.rarlab.rar` | 1 |
| 974 | RayLink | `com.example.raylink_flutter` | 3 |
| 975 | ReadEra | `org.readera` | 4 |
| 976 | realme社区 | `com.realmecomm.app` | 1 |
| 977 | Reddit | `com.reddit.frontpage` | 6 |
| 978 | RJmao | `com.zhiwei.rjm` | 2 |
| 979 | Rotation | `com.pranavpandey.rotation` | 1 |
| 980 | RQrun | `cn.runningquotient.rq` | 1 |
| 981 | Samsung Music | `com.sec.android.app.music` | 1 |
| 982 | Sankaku Black | `com.sankakucomplex.channel.black` | 1 |
| 983 | SecurityAnalysis | `com.realme.securitycheck` | 2 |
| 984 | Showcaller | `com.allinone.callerid` | 1 |
| 985 | Soul | `cn.soulapp.android` | 11 |
| 986 | SpeedTest | `org.zwanoo.android.speedtest` | 2 |
| 987 | Spotify | `com.spotify.music` | 1 |
| 988 | Steam | `com.valvesoftware.android.steam.community` | 1 |
| 989 | SteamPY | `com.steampy.app` | 4 |
| 990 | TapTap | `com.taptap` | 5 |
| 991 | Telegram | `org.telegram.messenger` | 5 |
| 992 | Telegram | `org.telegram.messenger.web` | 5 |
| 993 | Telegram+ (Plus Messenger) | `org.telegram.plus` | 4 |
| 994 | TeraBox | `com.dubox.drive` | 5 |
| 995 | TextNow | `com.enflick.android.TextNow` | 4 |
| 996 | TikTok | `com.zhiliaoapp.musically` | 4 |
| 997 | TIM | `com.tencent.tim` | 3 |
| 998 | tita搜索 | `so.tita` | 1 |
| 999 | ToDesk | `youqu.android.todesk` | 3 |
| 1000 | TradingView | `com.tradingview.tradingviewapp` | 2 |
| 1001 | Tumblr | `com.tumblr` | 1 |
| 1002 | TwiTake | `downloadtwittervideo.twitterdownloader.twittervideodownloader.twittersaver` | 2 |
| 1003 | U净 | `com.midea.vm.washer` | 3 |
| 1004 | UC浏览器 | `com.UCMobile` | 7 |
| 1005 | UPUPOO动态壁纸 | `com.upupoo.apu.mobile` | 2 |
| 1006 | UU远程 | `com.netease.uuremote` | 1 |
| 1007 | v2rayNG | `com.v2ray.ang` | 2 |
| 1008 | Via | `mark.via` | 1 |
| 1009 | VIVO 电子书 | `com.chaozh.iReader` | 3 |
| 1010 | vivo 官网 | `com.vivo.space` | 4 |
| 1011 | vivo浏览器 | `com.vivo.browser` | 4 |
| 1012 | vivo应用商店 | `com.bbk.appstore` | 3 |
| 1013 | VMOS Pro | `com.vmos.pro` | 2 |
| 1014 | Voice | `com.google.android.apps.googlevoice` | 1 |
| 1015 | WakeUp课程表 | `com.suda.yzune.wakeupschedule` | 4 |
| 1016 | Warplane Inc. Online | `com.DL.war.planes.inc.online.bomber.fighter.aircraft.ww2` | 1 |
| 1017 | WE Learn | `com.sflep.course` | 3 |
| 1018 | WeiboBig | `com.sina.weibocare` | 1 |
| 1019 | WiFi万能钥匙 | `com.snda.wifilocating` | 7 |
| 1020 | WiFi万能钥匙 | `com.wifitutu` | 1 |
| 1021 | WiFi智能钥匙 | `com.bjsk.intelligent` | 1 |
| 1022 | WPS Office | `cn.wps.moffice_eng` | 18 |
| 1023 | WPS Office Lite | `cn.wps.moffice_i18n` | 2 |
| 1024 | X(推特) | `com.twitter.android` | 20 |
| 1025 | Xfinity | `com.xfinity.digitalhome` | 1 |
| 1026 | YouTube | `by.green.tuber` | 1 |
| 1027 | YouTube | `com.google.android.youtube` | 19 |
| 1028 | YouTube Music | `app.revanced.android.apps.youtube.music` | 1 |
| 1029 | YouTube Music | `com.google.android.apps.youtube.music` | 3 |
| 1030 | YouTube ReVanced | `app.revanced.android.youtube` | 3 |
| 1031 | YouTube RVX | `anddea.youtube` | 1 |
| 1032 | ZAKER | `com.myzaker.ZAKER_Phone` | 1 |
| 1033 | Zepp Life | `com.xiaomi.hm.health` | 1 |
| 1034 | ZK助手 | `com.custom.zktimehelp` | 1 |
| 1035 | ZzzFun | `org.daimhim.zzzfun` | 2 |
| 1036 | ギリギリ愛 | `com.jxhy.kuwan.gga` | 1 |

---

## 十、来源与致谢

- 主订阅：[oklazeno/gkd-subscription](https://github.com/oklazeno/gkd-subscription)
- 抖音短剧规则：[Alone-show/gkd-douyin-playlet-ad-skip](https://github.com/Alone-show/gkd-douyin-playlet-ad-skip)
- 规则引擎：[GKD](https://github.com/gkd-kit/gkd)

本仓库仅为上述两份公开订阅的合并分发，规则内容版权与维护归原作者；`author` 字段署名为本仓库维护者。
