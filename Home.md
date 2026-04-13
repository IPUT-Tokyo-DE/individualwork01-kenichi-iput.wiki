## クラスの関連性と処理のフロー

---

## 1. 全体のクラス構成図

本プロジェクトは、役割ごとに5つのクラスに分かれています。

- **GameManager**: ゲーム全体の状態（スコア、勝敗）を管理。
- **EnemyManager**: 敵集団の生成と、集団としての動きを制御。
- **PlayerController**: プレイヤーの操作と被弾処理。
- **EnemyController**: 敵個別の移動処理と被弾処理。
- **BulletController**: 弾の物理的な移動と自動消滅。

---

## 2. GameManager：中心となる司令塔

このプロジェクトで最も重要なのが **シングルトン・パターン** を採用した `GameManager` です。

- **静的なアクセス**: `public static GameManager Instance` を通じて、他のどのクラスからでも `GameManager.IsGameOver = true;` のように直接状態を書き換えられます。
- **状態管理**:
  - `score`: `PlayerPrefs` を利用してハイスコアを保存。
  - `activeEnemyNum`: 敵が倒されるたびに減算し、0になると「ゲームクリア」を判定します。

> **設計の意図**: 各オブジェクトがバラバラに判定するのではなく、中央でフラグを一括管理することで、バグを防ぎます。

---

## 3. Manager と Controller の連携（Enemy）

「集団」を管理する `EnemyManager` と、「個」を制御する `EnemyController` の関係を読み解きます。

- **生成 (Spawn)**: `EnemyManager` が2次元配列 `enemys[column, row]` を作成し、敵をグリッド状に配置します。
- **一斉移動**: 
  1. `EnemyManager` がコルーチン（`MovingLoop`）で一定時間ごとに全エネミーに移動命令を出します。
  2. 1体でも端（`horizontalLimit`）に触れると、次のフレームで全体が「一段下がり、進行方向を反転」します。
- **可変スピード**: `SpeedTable` を参照し、残りの敵の数が減るほど移動速度を上げる処理が実装されています。

---

## 4. プレイヤーの入力処理と挙動

`PlayerController` は、最新の **Input System** パッケージを利用したイベント駆動型です。

- **OnMove**: 移動スティックの値を `Vector2` で受け取り、`Update` 内で位置を更新します。
- **OnJump (射撃)**: ジャンプボタン（Space等）が押された瞬間に `Instantiate` で弾を生成します。
- **被弾処理**: 
  - 敵との接触：即ゲームオーバー。
  - 敵の弾との接触：`remainNum`（残機）を減らし、コルーチン `Blink` で一定時間点滅（無敵演出）させます。


---

## 5. オブジェクトの生成と消滅の流れ

弾（Bullet）のライフサイクルに注目してください。

1. **生成**: `PlayerController` または `EnemyController` が `Instantiate` を実行。
2. **初速度**: `BulletController` の `Start` メソッド内で `Rigidbody2D.linearVelocityY` に速度を代入し、等速直線運動を開始。
3. **衝突**: `OnTriggerEnter2D` 等で対象にダメージを与え、弾自身は `Destroy(gameObject)`。
4. **自動消滅**: どこにも当たらなかった場合、`Destroy(gameObject, 2.0f);` により2秒後にメモリから解放されます。

---

## 6. ゲーム状態の変化（処理フロー）

### 敵を倒した時
`EnemyController.OnTriggerEnter2D` 
→ 自身の `gameObject` を非アクティブ化 
→ `GameManager.AddScore` で加算 
→ `GameManager.ActiveEnemyNum` を減算

### ゲームオーバー時
各コントローラーから `GameManager.IsGameOver = true` 
→ UI表示 
→ `waitForRestart` が有効化 
→ Enterキー入力で `SceneManager.LoadScene` が実行され、リスタート。

---

## まとめ：効率的な設計のポイント

- **疎結合な設計**: 弾は「誰が撃ったか」を意識せず、当たった相手のタグを確認するだけで動作します。
- **コルーチンの活用**: `EnemyManager` の移動やプレイヤーの点滅など、時間経過を伴う処理を `IEnumerator` でスマートに記述しています。
- **データの正規化**: `Mathf.Clamp`（移動制限）や `Mathf.Abs`（端判定）など、数学的な関数を活用して可読性を高めています。