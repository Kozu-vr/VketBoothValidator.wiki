# ツールが検証できないルールのチェック方法
Vket booth validatorと合わせて全ての規定をチェックできるような補足のwikiを作成中です。随時加筆。

## ワールドアップロード時のサイズが10MB以内
ワールドを一度ビルドしてログファイルの情報を確認する。
プロジェクト内にVRC用の設定を反映したくない場合はプロジェクトをコピーしてから実施する。
1. VRCWorld(Assets/VRCSDK/prefabs/Worldにある)をシーンに追加 
2. ツールバーのVRChat SDK>Show Build Control Panelを表示
3. （最初のビルド時のみ）「Setup Layers for VRChat」ボタンを実行。
4. （最初のビルド時のみ）「Setup Collision Layer Matrix for VRChat」ボタンを実行。
5. Test > NewBuild を実行（VRChatが起動するが終了してOK)
6. ConsoleのOpen Editor Logからログを開いて`customscene.vrcw`を検索
![Editor log](https://user-images.githubusercontent.com/46106857/50633967-6ecac300-0f90-11e9-9fe0-5daa6d5a9ad3.png)
7. `Compressed Size`がダウンロードサイズ（その下にはアセットごとのサイズもあるので参考にできます）
![Editor log](https://user-images.githubusercontent.com/46106857/50634101-e567c080-0f90-11e9-9cde-335fb18238d8.png)
## SetPass callsとBatchesの値
1. UnityのGameウインドウの右上にあるStatsボタンを押すと統計情報が表示される。
2. その中にSetPass callsとBatchesがあるので確認する。
<img src="https://user-images.githubusercontent.com/46106857/50632631-ddf1e880-0f8b-11e9-9f38-3fd7cb16099f.png" width="auto">

運営に確認したところライトの設定は~CullingMask設定無し(everything)のRealtime DirectionalLight１灯（プロジェクト初期状態）を想定~ オブジェクト用の設定：DirectionalLightとPointLight　Baked　Softshadow　CullingMask(PlayerとPlayerLocal以外)を想定しているとのこと。


## 名前が「CVS」のフォルダ、ファイル、「.」で始まるフォルダ、ファイル
Unity上からは見れないのでエクスプローラーでUnityのプロジェクトフォルダを確認する。

## コンポーネントに関する規定
- VRC_Triggerの設定値は検証対象外のため、ブースに使用している場合は以下の項目に使用可能な値を設定しているか確認してください。
  - Broadcast Type
  - Trigger
  - Action
- コンポーネントを使用した時の処理の重さについては検証しないので、Cloth、Particle、BoneありのAnimation等を使用する場合は注意が必要です。

## ペデスタルアバターに関する規定
自分のアバターとしてVRChatにアップロードし、Avater画面の「Avatar Stats」ボタンを押して各種情報を確認する。

<img src="https://user-images.githubusercontent.com/46106857/50632865-9029b000-0f8c-11e9-868f-d3efcba712f3.png" width="480">

## 提出用UnityPackageの作成
不要な依存ファイルを含めないよう注意してください。
- エクスポート時に依存ファイルを確認する手順

![Export Package](https://user-images.githubusercontent.com/46106857/50813006-465c1380-1358-11e9-9fb4-d550c493e8a0.png)

1. Projectタブでベースフォルダ（図ではDemo_boothフォルダ）を選択し右クリックから「Export Package...」を実行。
2. 表示されたウインドウの下部に「Inclue dependencies」にチェックが入っていることを確認。
3. 依存しているフォルダ/ファイルが表示されるので、ベースフォルダ外で依存OKなアセット（VRCSDK、DynamicBone、運営準備のシェーダーなど）以外のアセットを参照していないか確かめる（上の図だとフォルダ外のマテリアルがあるのでNG）
4. 「Inclue dependencies」のチェックを外すとベースフォルダのみの選択に切り替わるので「Export...」を実行して.UnityPackageファイルを保存する。

- 「Inclue dependencies」にチェックを入れるとVketBoothValidatorをはじめとするスクリプトのあるフォルダが依存先として選択されますが使用していなければチェックを外してエクスポートすれば問題ありません。（[詳細](https://support.unity3d.com/hc/en-us/articles/208240283-Export-Package-exports-everything)）
- 提出用にUnitypackage化してから**新プロジェクト作成→インポートして正しく表示されるか最終確認する**とパッケージ化の時の不備を見つけやすいです。

## 規約に書いていないけどチェックした方がよさそうな項目
- ブースをプレハブ化した後でシーン内のブースの構成を変更したままプレハブの更新を忘れていないか
- 配布プレハブのPickupオブジェクト（Animationつき）を使う場合、コライダーをMeshColliderに変更していないか。
- アニメーションさせるオブジェクト（on/offさせるだけのものも含む）をOcculuder staticやOcculder staticの下に配置していないか。