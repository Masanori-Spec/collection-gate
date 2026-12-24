# CollectionGate | Blenderの除外フラグ引継票

[配布ZIPをダウンロード](./CollectionGate-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 計算・比較（配布ZIP内: `METHODS.md`） · 検証（配布ZIP内: `VERIFICATION.md`） · [MIT](LICENSE)

Blenderで作業用のコレクションを外したら、一緒に置いていたアクセサリまで消えた。別コレクションと共有されているケープは残った。必要なオブジェクトだけをViewLayerに含めるため、どの除外フラグを変更すべきでしょうか。

CollectionGateは手で記録したコレクション木、各オブジェクトの所属先、元の最終除外フラグ、固定フラグから、指定した対象の所属・非所属を成立させる**最少の最終フラグ変更数**を求めます。同数なら、指定対象外のオブジェクトの所属変化も減らします。

## 見本

確認票（配布ZIP内: `examples/studio/review.html`） · PDF（配布ZIP内: `examples/studio/review.pdf`） · 実Blenderレンダー比較PDF（配布ZIP内: `examples/studio/native-review.pdf`） · Blenderネイティブファイル（配布ZIP内: `examples/studio/studio.blend`）

7コレクション、9オブジェクト、既存Baselineから独立した3つの要求。
- Clean：Guide/Note/VariantTagを外すにはReference/Notes/Switchesを除外。Pinを残すためTrinketsを有効化。最少4フラグ変更です。その結果Accentも入る（対象外変化1）。
- Accessory：Accentのみ追加したい場合、Trinketsを有効にすると1変更・対象外変化0。Extrasを有効にする最少数の別案ではBackdropも入るため選びません。
- Hold：Torsoを外すにはCharacterを外す必要がありますが固定フラグなので不可。HoldのViewLayerは生成しません。

BaselineではExtrasが除外なのに子Switchesは有効で、Pinが所属しています。Blender 4.3.2で実測した通り、親の除外を操作すれば子フラグにも伝播しますが、親が除外のまま子を再有効化した最終状態では子の直接所属オブジェクトは含まれます。**最終フラグの状態と、親のクリック操作は別物**です。

studio.blendをBlender 4.3.2で開き、ViewLayerをBaseline / Clean / Accessoryに切り替えます。色付き四角はオブジェクトの代替合成素材。本当の服飾モデルではありません。同梱レンダーはCyclesで実際に描画したものです。

## 自分の入力で使う

Python 3.10以上・標準ライブラリのみ。Windows は python3 を py -3 に置換可能。
```sh
python3 collectiongate.py examples/studio.json my_review
```
未作成フォルダを出力指定。計画JSONと確認HTML/SVGが生成されます。成功0、1件以上不可の要求がある場合2（個別に成立する解は記録する）、入力・出力エラー1です。見本ではHoldがあるため終了2が正常です。

studio.json（配布ZIP内: `examples/studio.json`） をコピーして編集。
- collections：1〜16個。id（英字始まり英数字/下線24字まで）、parent（親idまたはnull、循環なし・単一親）、excluded（既存の最終除外フラグ）、locked（最終フラグを維持）。
- objects：1〜25個のオブジェクト名と、1個以上の直接所属コレクションID。重複所属可。親の所属を子にコピーしない。
- targets：1〜8件の要求。visible、hiddenは必須所属・非所属リスト。残りはどちらでもよいが、変化数を二次目的にします。

計画は既存の任意.blendを読んだり変更しません。あくまで手記録に基づき、新しい合成シーンを作るツール。実ファイルを操作する前に、リンク先、最終フラグ、実所属を確認してください。

## 注意

対象はBlender 4.3.2で検証したLayerCollection.excludeの最終値のみ。ロックは「既存最終値の保持」であり、既存レイヤーの操作中に一時変更がないことや最少クリックを保証しません。ネイティブ例はすべて新規レイヤーに構築し、親から子へ明示設定後に全最終値を確認。共有コレクションの複数親、別のhide/holdout/indirect、オブジェクト非表示、ライブラリリンク、ドライバ、インスタンス、コンポジット、遮蔽、照明は対象外。所属は実画像での視認性や秘匿を保証しません。非公開作業の検証のみ。
