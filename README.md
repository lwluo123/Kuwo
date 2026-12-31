# Kuwo

酷我音乐签到 Loon 插件备份（两套）。

## KuWoTask（bb 版）

- 插件：`KuWoTask.lpx`，脚本：`kuwotask.js`
- 作用：酷我音乐自动签到、领金币、抽奖等每日任务（cron 7:15–23:15 每小时一次）；助手面板访问 `360.com/kuwo` 登录配置
- 参数：手机号（Web 登录，可留空）、OCR 密钥（验证码识别，可留空）、每次通知开关
- 导入：`https://raw.githubusercontent.com/lwluo123/kuwo/main/KuWoTask.lpx`
- MITM 仅劫持 `360.com`
- 原作者：bb（Yu9191 / ios151，圈内称 baby 佬）；原仓库 `Yu9191/Rewrite` 因账号被封已失效，文件取自第三方备份 MilesLabPro/Rewrite-ios151，脚本引用已改指向本仓库

## KuWoSign（大圣版）

- 插件：`KuWoSign.lpx`，脚本：`kuwo.js` + `kuwo_Cookies.js`
- 作用：酷我音乐签到、听歌、收藏、抽奖、宝箱、打卡、兑换会员等（cron 每 12 分钟，7:00–23:59）
- 用法：开启插件「获取Cookies」开关，网页版酷我登录抓取 Cookie（userid+websid）后关闭开关
- 导入：`https://raw.githubusercontent.com/lwluo123/kuwo/main/KuWoSign.lpx`
- MITM：`*.kuwo.cn`
- 原作者：大圣（MCdasheng），General℡ 修改，源自 General74110/Scripts

仅供个人学习使用，版权归原作者所有。
