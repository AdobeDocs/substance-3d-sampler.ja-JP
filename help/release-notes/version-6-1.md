---
description: 新機能、改善点、およびワークフローの機能強化について詳しくは、 Substance 3D Samplerバージョン6.1のリリースノートを確認してください。
title: バージョン6.1
hold: false
source-git-commit: 5d4bac88a555a8d46d2480d1d835e116c28645f4
workflow-type: tm+mt
source-wordcount: '1424'
ht-degree: 0%
---

# バージョン6.1

**Kouign amann** （ブレトンのレイヤーペストリー）

![代替テキスト](../../help/assets/Sampler_splash_large.jpg)

このリリースでは、パフォーマンスモードが導入され、誰でもワークフローを遅くすることができる設定をオフにできます。また、安定性が自動的に向上して、軽量のハードウェア上のユーザーを保護します。

主な新機能は次のとおりです。

## パフォーマンスモード

Samplerでは、より高速で応答性の高いエクスペリエンスを実現します。 新しい&#x200B;**パフォーマンスモード**&#x200B;では、ワークフローを遅くするすべての設定（解像度の制限、シャドウ、ディスプレイスメントの画質、パストレース）をまとめることができます。 パフォーマンスと応答性を向上させる必要のない機能をオフにします。

詳細情報&#x200B;[*こちら*](https://www.adobe.com/go/substance-3d-sampler-6.1-performance-mode)

![](../assets/v6.1/6_1-Performance_Mode.png)

## 最小仕様のマシンのサポートを改善

お使いのハードウェアが[最小仕様](../getting-started/system-requirements.md)を下回ると、Samplerが自動的に調整されて状態が安定します。 動作が遅くなったり、クラッシュが発生したりする可能性が最も高い機能は、自動的にオフになります。

詳細情報&#x200B;[*こちら*](https://www.adobe.com/go/substance-3d-sampler-6.1-low-specs-mode)

![](../assets/v6.1/6_1-Checked.png)

## V6.1.1リリースノート

*（リリース：2026年12月15日）*

**修正済み：**

* [3D ビュー]組み込みのメッシュを修正します
* [アプリケーション] sbsar書き出しを修正

## V6.1リリースノート

*（リリース：2026年12月8日）*

**追加済み**

* &amp;lbrack;3D ビュー&amp;rbrack；組み込みメッシュを再分割して更新する
* &amp;lbrack;Application&amp;rbrack；最小ハードウェア要件の警告をレポートする新しい方法
* &amp;lbrack;Captis&amp;rbrack;オプションを追加して、4と8の偏光角度から選択
* &amp;lbrack;Captis&amp;rbrack；切断されたCaptisデバイスを検出
* &amp;lbrack;Captis&amp;rbrack; New Captisクイックアクション
* &amp;lbrack;Content&amp;rbrack; Embroideryスターターアセットとメッシュアセットを更新
* &amp;lbrack;Export&amp;rbrack；書き出しエラーをユーザーに適切にレポートする
* &amp;lbrack;Export&amp;rbrack; Unreal エンジン 4の書き出しプリセットを更新（Unreal エンジン 5に名前変更）
* &amp;lbrack；パフォーマンス&amp;rbrack;ファイルからのアセット作成が非同期になりました
* &amp;lbrack;Performance&amp;rbrack;メインスレッドからワーカースレッドにワークロードを移動します
* &amp;lbrack；パフォーマンス&amp;rbrack；新しいパフォーマンスモード
* &amp;lbrack;Project&amp;rbrack;プロジェクトの保存に失敗した場合にユーザーに警告
* &amp;lbrack;Scripting&amp;rbrack;アセットの新しいgenerate_thumbnailメソッドとリソースの新しいtypeプロパティ
* &amp;lbrack；スクリプト&amp;rbrack; Pythonモジュールから3Dビュースナップショットをファイルにレンダリング
* &amp;lbrack;UI&amp;rbrack;ドロップゾーンの任意の場所をクリックすると、ファイルダイアログが開きます
* &amp;lbrack;UI&amp;rbrack;ツール（イコライズ、切り抜き、タイリング、変形、修復、カラーなど）への左側のナビゲーションバーショートカット
* &amp;lbrack;UI&amp;rbrack; qt-spectrumをアップグレードして最新のアイコンを取得

**修正済み**

* &amp;lbrack;3D ビュー&amp;rbrack；直ちにUV オフセットと回転を修正、OpenPBRの標準スケールを除去
* &amp;lbrack;3D ビュー&amp;rbrack; LinuxでのHydra ビューポートレンダリングの修正
* &amp;lbrack;3D ビュー&amp;rbrack; ビューポートの削除中にステージの編集が行われないようにして、クラッシュを防止します。
* &amp;lbrack;3D ビュー&amp;rbrack；表示されているアセットを変更するときに、ディスプレイスメント(Height)情報を適切に削除する
* &amp;lbrack;3D ビュー&amp;rbrack; メッシュの削除時にドキュメントを正しく更新する
* &amp;lbrack;Analytics&amp;rbrack; Analytics SDKが初期化に失敗した場合にクラッシュを防止する
* &amp;lbrack;Application&amp;rbrack;ダイナミックフィルタデバッグ情報の計算時にサーフェスがアクティブなままであることを確認する(&amp;R)
* &amp;lbrack;Application&amp;rbrack; シーンの終了時にクラッシュを修正
* &amp;lbrack;Application&amp;rbrack; Asset Databaseサービスのシャットダウン中にアセットを削除する際に発生する可能性のあるクラッシュを修正
* &amp;lbrack;Application&amp;rbrack; Fix Eclair shutdown resource and producer lifetime
* &amp;lbrack;Application&amp;rbrack; Qtとアプリケーションシャットダウンのパスを強化します。
* &amp;lbrack;Application&amp;rbrack; RAMとVRAMのセーフティマージンにより、最小仕様を下回る検出を改善します
* &amp;lbrack;Application&amp;rbrack；保留中のキャッシュ要求が完了するまでバッチレンダラを有効にする
* &amp;lbrack;Application&amp;rbrack;Substanceフレームワークへの同時アクセスによって発生するクラッシュを防止する
* &amp;lbrack;Application&amp;rbrack; nodeがアクセス前にnullでないことをテストしてクラッシュを防ぐ
* &amp;lbrack;Application&amp;rbrack；空のベクトルの最初の要素へのアクセスが原因で発生するクラッシュを防ぐ
* &amp;lbrack;Application&amp;rbrack; invalidateVisibleIfsのクラッシュを防止する
* &amp;lbrack;Application&amp;rbrack;データベースサービスの停止中にアセットを作成する際にクラッシュを防止する
* &amp;lbrack；アプリケーション&amp;rbrack；終了時に競合状態を回避
* &amp;lbrack;Application&amp;rbrack; クラッシュを防ぐためにキャッシュデバッグ情報スレッドを安全にする
* &amp;lbrack；アセット&amp;rbrack;リソースが適切にロックされた状態で保護されていることを確認
* &amp;lbrack;Assets&amp;rbrack;メインスレッドのツリーコレクションモデルを更新する
* &amp;lbrack;Captis&amp;rbrack; Bug with intensity value in manual mode
* &amp;lbrack;Captis&amp;rbrack;バックエンドで許可されているサイズより大きいゾーンをユーザーが選択できないようにする
* &amp;lbrack；チャンネル設定&amp;rbrack; ASMでSpecularColorが二重に発生する
* &amp;lbrack；チャンネル設定&amp;rbrack；文字列から作成された使用法のIDを修正
* &amp;lbrack;Content&amp;rbrack; Atlas Scatterの不透明度の問題
* &amp;lbrack;Content&amp;rbrack; Embroideryフィルターにメタリック機能がありません
* &amp;lbrack;Content&amp;rbrack; Fix Perioentation filter
* &amp;lbrack;Content&amp;rbrack; Fix category of Stylization filter and some fix in resources panel
* &amp;lbrack;Content&amp;rbrack; Update Fill filter
* &amp;lbrack;Creative Cloud&amp;rbrack; Creative Cloud内の3Dアセットへのパスを修正
* &amp;lbrack;エンジン&amp;rbrack;ジョブが取り消されているときにエンジンデータにアクセスするとクラッシュが発生しない
* &amp;lbrack;Export&amp;rbrack；構造体のツリーがnullでないことを確認するために防御コードを追加します。
* &amp;lbrack;SBS生成のクラッシュを回避するための書き出し&amp;rbrack；防御コード
* &amp;lbrack;Export&amp;rbrack;カスタム使用状況がエンジンで認識されている場合でも、出力を有効にする
* &amp;lbrack；書き出し&amp;rbrack；書き出しプリセットを修正
* &amp;lbrack;Export&amp;rbrack; 法線マップがUSDでRAWとして書き出される
* &amp;lbrack;Export&amp;rbrack;プリセットを使用して書き出す場合に、使用法の代わりに出力ラベルを使用する
* &amp;lbrack;表示されるパラメーター&amp;rbrack;ダイナミックフィルターの表示されるパラメーターを修正
* &amp;lbrack;表示されるパラメーター&amp;rbrack；名前の変更時に表示されるパラメーターの更新を修正
* &amp;lbrack;Filters&amp;rbrack；各プラットフォームのすべての実行で、動的フィルターのツィーク識別子が同一であることを確認
* &amp;lbrack；フィルター&amp;rbrack;サポートされていない使用状況を自動タイリングマップ選択で非表示
* &amp;lbrack；画層&amp;rbrack；画層の表示設定を変更すると、常に構造が再作成されます。
* &amp;lbrack;クローンスタンプを何かの上に統合すると、レイヤーがクラッシュする&amp;rbrack;
* &amp;lbrack；レイヤ&amp;rbrack; スタックにジェネレータを直接挿入すると、ツイークとノード名が正しく設定されるようになりました
* &amp;lbrack;Layers&amp;rbrack; Inserting a generator with Fill correct a pickerにテクスチャが表示されます
* &amp;lbrack;Layers&amp;rbrack；描画中に塗りのターゲットを変更するとクラッシュが発生しない(&amp;R)
* &amp;lbrack；レイヤー&amp;rbrack;プロジェクト内のマテリアルを切り替えるときにプロパティパネルを更新
* &amp;lbrack;Localization&amp;rbrack；中国語の文字セットのコンプライアンスをGBに修正18030
* &amp;lbrack;物理サイズ&amp;rbrack;物理サイズが無効な場合は物理スケールを無効にする
* &amp;lbrack;物理サイズ&amp;rbrack；入力中に物理サイズと入力サイズを編集可能にする
* &amp;lbrack;クローンスタンプにペイントした後に保存時のプロジェクト&amp;rbrack;クラッシュ
* &amp;lbrack;Project&amp;rbrack;セッション名とプロジェクト名が実際に保存されていることを確認
* &amp;lbrack；プロジェクト&amp;rbrack；保存中に編集が行われたときに、プロジェクトを変更マークしたままにする(&amp;R)
* &amp;lbrack；プロジェクト&amp;rbrack;ツリー保存時のクラッシュを防ぐ
* &amp;lbrack;Project&amp;rbrack；破損したプロジェクトをデータベースから復元すると元に戻る
* &amp;lbrack；クイックアクション&amp;rbrack; スタックに画像がない場合に画像選択ポップアップを表示
* &amp;lbrack；クイックアクション&amp;rbrack；クイックアクションの問題を修正；クイックアクションをキャンセルしてもクイックスタートが閉じられない
* &amp;lbrack；クイックアクション&amp;rbrack；読み込みテクスチャで、一部のチャンネルを有効にするかどうかを確認する
* &amp;lbrack；クイックアクション&amp;rbrack;クイックアクションの読み込みに失敗した場合のクラッシュを防ぐ
* &amp;lbrack；クイックアクション&amp;rbrack;クイックアクションコンテンツを更新
* &amp;lbrack；レンダリング&amp;rbrack; ASM マテリアルのcombineNormalAndHeightを修正
* &amp;lbrack；レンダリング&amp;rbrack; Vulkanで表示可能なテクスチャの使用状況を修正
* &amp;lbrack；レンダリング&amp;rbrack；一意の使用状況の出力が変更されたときにツリーをダーティにマークする
* &amp;lbrack；レンダリング&amp;rbrack;メッシュの切り替え時にマテリアル値とレンダリング設定を保持
* &amp;lbrack；レンダリング&amp;rbrack；計算するツリーノードの計算に正しい参照構造を使用
* &amp;lbrack;Scripting&amp;rbrack; render_parameterでタイリングシーンを適用
* &amp;lbrack;Scripting&amp;rbrack；書き出し中に問題が発生した場合にストールしない
* &amp;lbrack;Scripting&amp;rbrack; import_images()が読み込まれたレイヤーを返すことを確認
* &amp;lbrack；スクリプト&amp;rbrack；画像アセット参照への画像の微調整の設定が失敗する
* &amp;lbrack；スクリプト&amp;rbrack; Pythonスクリプトエラーをログパネルに表示
* &amp;lbrack;Scripting&amp;rbrack; get_filters()が動的フィルターを返しません
* &amp;lbrack;Thumbnail&amp;rbrack;サムネール生成時のクラッシュを修正
* &amp;lbrack;Thumbnail&amp;rbrack;レイアウト変更時にサムネールジェネレータを再作成
* &amp;lbrack;UI&amp;rbrack;アセットを変更すると、Heightスケールがスライダーの最大値に設定されることがある
* &amp;lbrack;UI&amp;rbrack;テクスチャの描画は、テクスチャピッカーをリアルタイムで更新します。
* &amp;lbrack;UI&amp;rbrack；最大化されていない状態でフルスクリーンモードに入ると、ウィンドウ全体が塗りつぶされるようになりました。
* &amp;lbrack;UI&amp;rbrack; Substanceマガジンへの壊れたリンクを修正
* &amp;lbrack;UI&amp;rbrack；書き出しのポップアップマージンを修正
* &amp;lbrack;UI&amp;rbrack;セクションのタイトルサイズを修正
* &amp;lbrack;UI&amp;rbrack；文字列内の誤りを修正する
* &amp;lbrack;UI&amp;rbrack；移動するパネルを左側のサブ画面に修正する
* &amp;lbrack;UI&amp;rbrack; LinuxファイルダイアログでGTKプラグインを使用
* &amp;lbrack;UI&amp;rbrack;クリックがクイックアクセサーを通過しないようにする
* &amp;lbrack;UI&amp;rbrack；絵文字を表示する際のクラッシュを防ぐ
* &amp;lbrack;UI&amp;rbrack; .ssaファイルを「Adobe Substance 3D Samplerアーカイブ」として名前変更（バージョンまたはベータ版を除く）
* &amp;lbrack;UI&amp;rbrack;マウス使用時にフリッカー可能な減速を復元
* &amp;lbrack;UI&amp;rbrack; 「新規マテリアルの作成」ダイアログの小さな修正