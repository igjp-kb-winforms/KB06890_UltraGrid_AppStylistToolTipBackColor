# AppStylistでUltraGridのデフォルトのツールチップに背景色を設定する

AppStylist で作成したスタイルライブラリを使って、UltraGrid の既定のツールチップに背景色を設定するサンプルです。
スタイルライブラリの `ToolTip` ロールで `BackColor` を指定し、アプリケーション起動時に `StyleManager.Load` で読み込むと、ツールチップの背景色が変わります。

詳しい解説は、KB 記事「[AppStylistでUltraGridのデフォルトのツールチップに背景色を設定する](https://kb.jp.infragistics.com/?p=6890)」を参照してください。

## ポイント

- [New StyleSet.isl](AppStyle_Tooltip/New%20StyleSet.isl): AppStylist のスタイルライブラリです。`ToolTip` ロールの `Normal` 状態に、背景色 (`232, 0, 0`) を指定しています。
- [Program.cs](AppStyle_Tooltip/Program.cs): `StyleManager.Load` で、スタイルライブラリを読み込んでいます。
- [Form1.cs](AppStyle_Tooltip/Form1.cs): `UltraGrid` に、ツールチップの確認用のデータ (`DataTable`) を設定しています。

## 実行方法

Visual Studio でソリューション `AppStyle_Tooltip.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.7.2 で、Infragistics Windows Forms v20.2 (Infragistics4.Win.UltraWinGrid.v20.2 など) を参照しています。参照先の DLL は含まれていないため、Infragistics Ultimate UI for Windows Forms をインストールしたうえで、参照を解決してください。
作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
