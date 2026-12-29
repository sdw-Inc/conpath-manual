---
layout: default
title: 進捗管理
parent: ロードマップ
nav_order: 1
has_children: false
---

# 進捗管理
{: .no_toc }

## 目次
{: .no_toc .text-delta }

1. TOC
{:toc}

---

### プロジェクトの進捗管理

各プロジェクトの進捗状況を確認することができます。
<br>進捗状況は
- タスクの完了数/タスクの総数
- タスクの完了数(%)
- タスクの完了日数/タスクの総日数
- タスクの完了日数(%)

の4種類で確認することができます。

  <table><tr><td>
    <img src="/assets/images/roadmap/progress/1.png">
  </td></tr></table>

  <table><tr><td>
    <img src="/assets/images/roadmap/progress/2.png">
  </td></tr></table>

  <table><tr><td>
    <img src="/assets/images/roadmap/progress/3.png">
  </td></tr></table>

  <table><tr><td>
    <img src="/assets/images/roadmap/progress/4.png">
  </td></tr></table>

進捗状況の表示は以下の方法で切り替えることができます。
1. 画面下の <img src="/assets/images/roadmap/progress/5.png" style="height:40px"> をクリックします。
2. ドロップダウンメニューからいずれかをクリックして、進捗の表示方法を切り替えます。

  <table><tr><td>
    <img src="/assets/images/roadmap/progress/6.png" width="80%">
  </td></tr></table>

---

### プロジェクトの状態の表示

[プロジェクトの状態]({% link projects/project-state.md %})によって、バーの見た目が変わります。

  <table><tr><td>
    <img src="/assets/images/roadmap/progress/10.png">
  </td></tr></table>

| 状態 | バーの見た目 |
| :--- | :--- |
| 計画中 | 点線の枠 |
| 進行中 | 青の塗りつぶし |
| 完了 | 灰色の塗りつぶし |

[当初計画]({% link projects/history.md %}#当初計画のタグ)を設定しているプロジェクトでは、終了日のずれが「当初比 +6 日」（遅れ）、「当初比 −3 日」（前倒し）のようにバーの右側に表示されます。

---

### タスクの進捗遅れアラート

当日より前に完了していないタスクは、ツリーとチャートと共に赤く表示されます。
<br>また、チャートでタスクをマウスでホバーすると[期限を過ぎています]とメッセージが表示されます。

  <table><tr><td>
    <img src="/assets/images/roadmap/progress/7.png" width="80%">
  </td></tr></table>


---

### 余裕日数の表示

マイルストーンが設定されているタスクグループでは、<br>
マイルストーンとその前のタスクの間で日数の余白がある場合、余裕日数としてチャートに表示されます。



  <table><tr><td>
    <img src="/assets/images/roadmap/progress/8.png" width="80%">
  </td></tr></table>


  <table><tr><td>
    <img src="/assets/images/roadmap/progress/9.png" width="80%">
  </td></tr></table>

  {: .note }
  余裕日数は日数に応じて色が変化し、アラート(5日以内)が赤色、警告(10日以内)が黄色で表示されます。
  日数は[設定>一般]({% link settings/general/index.md %}#マイルストーンまでの余裕日数を変更する)から変更できます。

---