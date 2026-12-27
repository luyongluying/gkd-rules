# 抖音黄果去广告 - GKD 订阅

用于自动跳过抖音短剧插播广告、信息流广告和黄果剧场广告。

## 订阅链接（复制到 GKD → 订阅 → + → 添加订阅）

主链接：
https://raw.githubusercontent.com/luyongluying/gkd-rules/main/gkd-sub.json5

备用加速（主链接慢时试这个）：
https://cdn.jsdelivr.net/gh/luyongluying/gkd-rules@main/gkd-sub.json5

## 包含规则

- 抖音（com.ss.android.ugc.aweme）5 组：
  1. 开屏广告-跳过
  2. 信息流广告-上滑划走
  3. 广告反馈问卷-上滑
  4. 广告弹窗-关闭
  5. 短剧插播广告-推广按钮上滑（识别「了解详情 / 立即下载 / 查看详情」等推广按钮后自动上滑）
- 黄果剧场（com.example.swift）3 组：开屏跳过、官方公告-点我知道了、会员购买页-返回
- 全局规则 1 组：通用开屏跳过

## 使用条件

GKD 无障碍服务开启、常驻通知开启，系统里给 GKD 设为电池无限制并允许自启动。
