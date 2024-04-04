HealthKit のデータを読み込むため、Info.Plistにこのキーの追加が必要
https://developer.apple.com/documentation/bundleresources/information_property_list/nshealthshareusagedescription


Xcodeから プロジェクト名→ターゲット→infoタブ
Properties一覧の一番下にカーソルを合わせる→現れた+ボタンをクリック

`Privacy – Health Share Usage Description`を入力
StringにはHealthKitをReadする理由を書く