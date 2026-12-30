---
layout: default
title: プロジェクト
nav_order: 4
has_children: true
---

# プロジェクト
{: .no_toc }

## 目次
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 各部の名称
<table><tr><td>
<img src="/assets/images/projects/1.png">
</td></tr></table>
<table><tr><td>
<img src="/assets/images/projects/2.png">
</td></tr></table>

### プロジェクト

プロジェクト一覧の行をクリックするとプロジェクトを新規タブで開きます。

- 状態の表示  
  進行中のプロジェクトには、名前の横に状態が表示されます。詳しくは[プロジェクトの状態]({% link projects/project-state.md %})をご参照ください。

- ステータス  
  計画中、進行中、完了などで一覧を絞り込みます。完了したプロジェクトは、[完了]を選択すると表示されます。

- アーカイブを表示  
  チェックを入れると、アーカイブしたプロジェクトも一覧に表示されます。

- 工数管理専用を表示  
  チェックを入れると、[工数管理専用プロジェクト]({% link journal/projects.md %})も一覧に表示されます。

### プロジェクト名と状態

プロジェクトを開くと、画面の左上にプロジェクト名と[状態]({% link projects/project-state.md %})が表示されます。変更した内容が保存されると、[保存済み]と表示されます。

{: .note }
組織の権限がオーナー、またはプロジェクトの権限が管理者の場合は、プロジェクト名をクリックすると編集画面が開きます。

### メニュー
<table><tr><td>
<img src="/assets/images/projects/3.png" width="50%">
</td></tr></table>

- 開く  
  .conpath形式のファイルを読み込むことで保存された時点のキャンバスの状態を復元します。

- 名前をつけて保存  
  現在のキャンバスの状態を.conpath形式のファイルに保存します。


- 印刷  
  現在のキャンバスの状態を印刷します。[Excelに出力]({% link projects/excel-export.md %})することもできます。

- ヘルプ  
  マニュアル、キーボードショートカットを確認できます。

- キャンバスの背景  
  キャンバスの背景色をカラーコードで指定します。  
  左の枠内をクリックするとカラーピッカーから選択することもできます。

### 設定メニュー
<table><tr><td>
<img src="/assets/images/projects/4.png" width="30%">
</td></tr></table>

- 工期を変更  
  プロジェクトの工期を設定します。

- 休日設定  
  プロジェクト全体の休日を設定します。  

- プロジェクトを編集  
  プロジェクトの編集画面を開きます。組織の権限がオーナー、またはプロジェクトの権限が管理者の場合に表示されます。

### ツールボックス
<table><tr><td>
<img src="/assets/images/projects/5.png" width="15%">
</td></tr></table>

- − 、＋ボタン  
  キャンバスを拡大/縮小します。

- 倍率表示ボタン  
  〇〇%部分をクリックすると拡大/縮小をリセットします。
<table><tr><td>
<img src="/assets/images/projects/6.png" width="10%">
</td></tr></table>

- 元に戻す（アンドゥ）  
  直前に行った操作を取り消して元に戻します。

- やり直し（リドゥ）  
  アンドゥで取り消した操作をもう一度実行します。

### ツールバー
<table><tr><td>
<img src="/assets/images/projects/7.png" width="5%">
</td></tr></table>

- ロック  
描画後も使用中のツールを選択したままにします。
<table><tr><td>
<img src="/assets/images/projects/8.png" width="5%">
</td></tr></table>

- 手のひら  
キャンバスのスクロールを行います。
<table><tr><td>
<img src="/assets/images/projects/9.png" width="5%">
</td></tr></table>

- 選択  
キャンバス内の要素を選択します。  
要素を選択状態にすると以下の操作を行うことができます。  
  ・単一または複数要素の移動  
  ・単一または複数要素の削除  
  ・単一または複数要素の複製  
  ・ダブルクリックまたはエンターキー：テキストの編集  
  ・単一要素の編集  
  ・[タスクの作成・編集]({% link projects/task/index.md %})  
  ・[マイルストーンの作成・編集]({% link projects/milestone/index.md %})  
  ・[ネットワーク線の作成・編集]({% link projects/dependence/index.md %})
<table><tr><td>
<img src="/assets/images/projects/10.png" width="5%">
</td></tr></table>

- タスク  
タスクを新規作成します。
<table><tr><td>
<img src="/assets/images/projects/11.png" width="5%">
</td></tr></table>

- マイルストーン  
マイルストーンを新規作成します。
<table><tr><td>
<img src="/assets/images/projects/12.png" width="5%">
</td></tr></table>

- 図形  
図形を挿入します。
<table><tr><td>
<img src="/assets/images/projects/13.png" width="5%">
</td></tr></table>

- テキスト  
テキストを挿入します。
<table><tr><td>
<img src="/assets/images/projects/14.png" width="5%">
</td></tr></table>

- 画像を挿入  
画像を挿入します。詳しくは[画像・PDFを挿入する]({% link projects/insert-files.md %})をご参照ください。
<table><tr><td>
<img src="/assets/images/projects/15.png" width="5%">
</td></tr></table>

- レーザーポインター  
キャンバス内にレーザポインターを描画します。
<table><tr><td>
<img src="/assets/images/projects/16.png" width="5%">
</td></tr></table>

- 消しゴム  
キャンバス内のアイテムを削除します。

### サイドバー
<table><tr><td>
<img src="/assets/images/projects/17.png" width="30%">
</td></tr></table>

タスクや図形を選択すると、画面の右側に詳細情報や編集可能項目が表示されます。  
タスクを選択した場合は、[担当者]({% link projects/task/assign-users.md %})・[関連リソース]({% link projects/task/assign-resources.md %})・[レイヤー]({% link projects/layer/index.md %})もここから変更できます。

### 右端のアイコン
<table><tr><td>
<img src="/assets/images/projects/21.png" width="59px">
</td></tr></table>

何も選択していないとき、画面の右端に表示されます。上から順に以下の画面を開きます。

- ライブラリ  
  使用頻度の高いアイテムを登録し、任意のタイミングでキャンバス上に貼り付けることができます。詳しくは[ライブラリを使用する]({% link projects/library/index.md %})をご参照ください。

- レイヤー  
  レイヤーの追加や表示の切り替えができます。詳しくは[レイヤーの管理]({% link projects/layer/index.md %})をご参照ください。

- コメント  
  組織内のメンバーとコメントのやり取りをすることができます。詳しくは[コメントのやり取りをする]({% link projects/comment/index.md %})をご参照ください。

- 履歴  
  ある時点の内容を保存し、変更点の確認や、前の内容に戻す操作ができます。詳しくは[履歴を使う]({% link projects/history.md %})をご参照ください。

- AI（ベータ版）  
  工程表について質問したり、作成や変更を頼んだりすることができます。詳しくは[AIチャットを使う]({% link ai/chat.md %})をご参照ください。

### レイヤーのウィンドウ

キャンバスの右下に常に表示され、レイヤーの選択と表示の切り替えができます。詳しくは[レイヤーの管理]({% link projects/layer/index.md %}#レイヤーのウィンドウを使う)をご参照ください。

### ミニマップ

キャンバスの右下にある[ミニマップを表示]アイコンをクリックすると、プロジェクト全体を縮小したミニマップが表示されます。詳しくは[検索とミニマップ]({% link projects/search.md %})をご参照ください。

### 行ヘッダー

見出しを入力したり、行の高さを編集したりすることができます。

### キャンバス

[プロジェクトの管理]({% link projects/manage-project/index.md %})で設定した範囲のカレンダーが生成されます。今日の日付は水色の線で表示されます。  
今日の日付が画面外にあるとき、[本日]ボタンをクリックすると今日の日付が画面内に表示されるようキャンバスがスクロールされます。
<table><tr><td>
<img src="/assets/images/projects/20.png" width="40%">
</td></tr></table>

{: .warning }
ページを離れるときにこのようなメッセージが出ることがあります。このページを離れるを選択すると変更した内容が保存されないため、
内容を保存したい場合はキャンセルを選択してください。