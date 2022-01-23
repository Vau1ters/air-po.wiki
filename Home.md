## 操作
- A/D: 横移動
- W: ジャンプ
- E: なんか操作(持つとか)
- Tab: インベントリ
- Space: ショップ(暫定)
- 左クリック: 発射
- ホイール: 武器切り替え

## 開発者コンソールでできること
- セーブデータ削除: `clearData()`
- セーブデータ改ざん: `changeMap('mapName')` ex) `changeMap('root')`
- デバッグ描画系: `debugDrawState.position`, `debugDrawState.collider`, `debugDrawState.bvh`の`true/false`切り替えできる

※セーブデータはlocalStorageに保存してあるのでそこ直接いじっても変えられます

## ステージ作るときに気を付けること
- 高さが1マスぶんしかない隙間とかを作ると挟まってWキー押しっぱなしにしたときにうるさくなるので避けるべし