# ツールが検証できないルールのチェック方法
ツールと合わせて全ての規定をチェックできるような補足のwikiを作成中です。

## 提出用UnityPackageの作成

不要な依存ファイルを含めないよう注意してください。

## ワールドアップロード時のサイズが10MB以内
- シーンにVRCWorldを追加 
- buildパネルでTest > NewBuild を実行
- エディタログを開いてcustomscene.vrcwを検索
- Compressed Sizeがダウンロードサイズ

## SetPass callsとBatchesの値
- UnityのGameウインドウの右上にあるStatsボタンを押すと統計情報が表示される。
- その中にSetPass callsとBatchesがあるので確認する。

## 名前が「CVS」のフォルダ、ファイル、「.」で始まるフォルダ、ファイル

## ペデスタルアバターに関する規定


