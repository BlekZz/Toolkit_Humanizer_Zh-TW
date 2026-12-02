---
name: humanize-tw
description: 手動呼叫台灣繁中工作寫作入口，潤飾草稿或根據你提供的資料起草。適用於客服、報告、SOP、公告與行銷文案。
disable-model-invocation: true
license: MIT
metadata:
  audience: user-slash
  role: domain
  version: "1.0.1"
---

# 台灣繁中工作寫作

從這個技能目錄讀取相鄰的 [`tw-work-writing/SKILL.md`](../tw-work-writing/SKILL.md)。依它判斷入口和場景，並從 `tw-work-writing/` 解析所需參考檔。只讀這次用得到的參考資料。

把使用者在技能名稱後提供的文字當作工作材料，依 `tw-work-writing` 完成實際成稿。若使用者只呼叫技能，請他貼上草稿或起草素材，並可順手註明用途。若相鄰技能未安裝，清楚說明應將 `humanize-tw/` 與 `tw-work-writing/` 一起放在同一個 `skills/` 目錄。

只交付正文；有缺項時在正文下另列「待確認」。使用者沒有要求時，不附修改說明或分析。使用者明確要求只診斷時，只指出問題，不提供改稿。
