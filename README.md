# 千川投放方法论 · qianchuan-ads

把一个商品的经营目标、素材证据和任务台账放在一起，判断今天还能测几条、哪些值得复测、哪些已具备放量条件。

**[打开 Skill](skills/qianchuan-ads/SKILL.md) · [阅读方法论](skills/qianchuan-ads/references/method.md) · [查看虚拟算例](skills/qianchuan-ads/references/examples.md)**

## 在 Codex 中使用

将完整的 [qianchuan-ads](skills/qianchuan-ads) 文件夹放入用户技能目录 `~/.codex/skills/`，保留其中的 `SKILL.md`、`agents`、`references` 和 `assets`。如果已配置 `CODEX_HOME`，使用该目录下的 `skills`。重新打开 Codex 后，可以直接提出这样的请求。

> 用 $qianchuan-ads 给新款通勤杯做一份首测方案。按自营和达人拆开，列出首批能测几条、要验证的两个创意和还缺的数据。只做离线试算。

> 用 $qianchuan-ads 复核这份任务表。先查止损，再按计划和池计算余量。区分能复测、值得追加、已有余额足够和证据不足的素材，给出具体算式。

## 复制模板开始一个产品

| 材料 | 用法 |
| --- | --- |
| [产品投放卡](skills/qianchuan-ads/assets/产品投放卡.md) | 记录商品范围、经营目标、预算、复测要求、止损条件与有效授权 |
| [千川投放测算表](skills/qianchuan-ads/assets/千川投放测算.xlsx) | 下载一份副本，按计划试算三池余量，按独立素材计算复测加权支付 ROI |
| [日常复盘](skills/qianchuan-ads/assets/日常复盘.md) | 记录素材观察、实验假设、实际回执、结算缺口和下一轮拍摄任务 |

## 看一个容易算错的决定

两笔完整复测分别消耗 50 元和 150 元，支付金额分别为 250 元和 300 元。单笔 ROI 是 5 和 2。按实耗加权的复测 ROI 为 **550 ÷ 200 = 2.75**。如果该产品晋级门槛为 3.40，直接平均会得到 3.50，并把素材错误地判为达标。

本仓库提供通用方法、空白模板和虚拟算例。每个产品单独确定目标、限额、时段和操作权限。技能本身不连接广告账户，不自动创建、追加或暂停任务。请把填写后的经营数据留在自己的受控工作区。
