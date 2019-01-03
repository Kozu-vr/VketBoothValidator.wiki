# ツールが検証できないルールのチェック方法
Vket booth validatorと合わせて全ての規定をチェックできるような補足のwikiを作成中です。随時加筆。

## ワールドアップロード時のサイズが10MB以内
- シーンにVRCWorldを追加 
- buildパネルでTest > NewBuild を実行
- エディタログを開いてcustomscene.vrcwを検索
- Compressed Sizeがダウンロードサイズ

## SetPass callsとBatchesの値
- UnityのGameウインドウの右上にあるStatsボタンを押すと統計情報が表示される。
- その中にSetPass callsとBatchesがあるので確認する。

## 名前が「CVS」のフォルダ、ファイル、「.」で始まるフォルダ、ファイル
Unity上からは見れないのでエクスプローラーでUnityのプロジェクトフォルダを確認する。

## コンポーネントに関する規定
整理中。

## ペデスタルアバターに関する規定
自分のアバターとしてVRChatにアップロードし、Avater画面の「Avatar Stats」ボタンを押して各種情報を確認する。

## 提出用UnityPackageの作成
不要な依存ファイルを含めないよう注意してください。

