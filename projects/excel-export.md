---
layout: default
title: Excelに出力する
parent: プロジェクト
nav_order: 1.3
has_children: false
---

# Excelに出力する
{: .no_toc }

工程表をExcelのファイルとして保存することができます。

## 目次
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 工程表をExcelに出力する

1. プロジェクトを開きます。

2. メニューから[印刷]をクリックします。またはCtrl(MacOSは Cmd) + Pキーを押します。

3. 印刷期間、用紙サイズ、用紙の向きなどを選択します。選択した内容は、Excelにも反映されます。

4. [Excel に出力]ボタンをクリックします。

   <table><tr><td>
   <img src="/assets/images/projects/excel-export/1.png" width="100%">
   </td></tr></table>

ファイル名には、プロジェクト名と期間が自動で入ります。

{: .note }
出力されるのは、画面に表示しているレイヤーのみです。  
[残した版を見る]({% link projects/history.md %}#残した版を見る)画面の[印刷]からも、同じように出力できます。

## 出力される内容

ファイルには、2つのシートが入ります。

### 工程表

キャンバスと同じ見た目の工程表です。タスクは図形で入るため、Excelで動かしたり、色を変えたりすることができます。

<table><tr><td>
<img src="/assets/images/projects/excel-export/2.png" width="100%">
</td></tr></table>

### タスク一覧

タスクとマイルストーンの一覧です。工種、作業名、開始日、終了日、作業日数、担当、先行作業、状態が入ります。

<table><tr><td>
<img src="/assets/images/projects/excel-export/3.png" width="100%">
</td></tr></table>

{: .note }
[表示モード]で週を選択していても、Excelでは1日ごとの表示になります。  
印刷のヘッダーに設定したロゴは、Excelには入りません。  
用紙サイズでA1、A0を選択した場合、Excelの用紙の設定はA3になります。

{: .warning }
Excelで編集した内容は、ConPathには反映されません。
