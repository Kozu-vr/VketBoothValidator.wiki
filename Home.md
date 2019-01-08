# ツールが検証できないルールのチェック方法
Vket booth validatorと合わせて全ての規定をチェックできるような補足のwikiを作成中です。随時加筆。

## ワールドアップロード時のサイズが10MB以内
ワールドを一度ビルドしてログファイルの情報を確認する。
1. VRCWorld(Assets/VRCSDK/prefabs/Worldにある)をシーンに追加 
2. ツールバーのVRChat SDK>Show Build Control Panelを表示
3. （最初のビルド時のみ）「Setup Layers for VRChat」ボタンを実行。
4. （最初のビルド時のみ）「Setup Collision Layer Matrix for VRChat」ボタンを実行。
5. Test > NewBuild を実行（VRChatが起動するが終了してOK)
6. ConsoleのOpen Editor Logからログを開いて`customscene.vrcw`を検索
![Editor log](https://user-images.githubusercontent.com/46106857/50633967-6ecac300-0f90-11e9-9fe0-5daa6d5a9ad3.png)
7. `Compressed Size`がダウンロードサイズ
![Editor log](https://user-images.githubusercontent.com/46106857/50634101-e567c080-0f90-11e9-9cde-335fb18238d8.png)
## SetPass callsとBatchesの値
1. UnityのGameウインドウの右上にあるStatsボタンを押すと統計情報が表示される。
2. その中にSetPass callsとBatchesがあるので確認する。
<img src="https://user-images.githubusercontent.com/46106857/50632631-ddf1e880-0f8b-11e9-9f38-3fd7cb16099f.png" width="auto">

運営に確認したところライトの設定はCullingMask設定無し(everything)のRealtime DirectionalLight１灯（プロジェクト初期状態）を想定しているとのこと。


## 名前が「CVS」のフォルダ、ファイル、「.」で始まるフォルダ、ファイル
Unity上からは見れないのでエクスプローラーでUnityのプロジェクトフォルダを確認する。

## コンポーネントに関する規定
- コンポーネントを使用した時の処理の重さについては検証しないので、Cloth、Particle、BoneありのAnimation等を使用する場合は注意が必要です。

## ペデスタルアバターに関する規定
自分のアバターとしてVRChatにアップロードし、Avater画面の「Avatar Stats」ボタンを押して各種情報を確認する。

<img src="https://user-images.githubusercontent.com/46106857/50632865-9029b000-0f8c-11e9-868f-d3efcba712f3.png" width="480">

## 提出用UnityPackageの作成
不要な依存ファイルを含めないよう注意してください。
整理中。
- 「Export Package...」を実行したときにVketBoothValidatorフォルダが依存ファイルとして選択されますがチェックを外してエクスポートすれば問題ありません。

## 規約に書いていないけどチェックした方がよさそうな項目
- ブースをプレハブ化した後でシーン内のブースの構成を変更したままプレハブの更新を忘れていないか
- 配布プレハブのPickupオブジェクト（Animationつき）を使う場合、アニメーションコントローラーを複製して使っているか？
- 配布プレハブのPickupオブジェクト（Animationつき）を使う場合、MeshColliderを使っていないか。