
# クラス関連図

```mermaid
classDiagram
    direction TB

    class GameManager {
        <<Singleton>>
        +static Instance
        +int score
        +int activeEnemyNum
        +bool isGameOver
        +AddScore(int)
    }

    class EnemyManager {
        -EnemyController[,] enemys
        -SpawnEnemys()
        -MoveEnemys()
        -Fire()
    }

    class EnemyController {
        -int score
        +Move(Vector2)
        +Fire()
        +OnTriggerEnter2D()
    }

    class PlayerController {
        -int remainNum
        -OnMove(InputValue)
        -OnJump(InputValue)
        -OnTriggerEnter2D()
    }

    class BulletController {
        -float velocity
        +Start()
    }

    %% 関連
    EnemyManager "1" --* "many" EnemyController : 管理・生成
    PlayerController ..> BulletController : Instantiate (生成)
    EnemyController ..> BulletController : Instantiate (生成)
    
    %% 静的アクセス（GameManagerへの参照）
    PlayerController ..> GameManager : 状態更新 (GameOver)
    EnemyController ..> GameManager : 状態更新 (Score/ActiveNum)
    EnemyManager ..> GameManager : 状態確認 (GameOver/ActiveNum)
```

- シングルトンによる「情報のハブ」
  - GameManager は唯一無二の存在（Singleton）として設計されています。
  - PlayerController や EnemyController は、お互いを直接知らなくても、GameManager を通じて「ゲーム終了」や「スコア加算」を共有できます。

- 「集団」と「個」の分離（Managerパターン）
  - EnemyManager は、エネミー全体の配置や一斉移動のアルゴリズム（端に当たったら下がる等）を担当します。
  - EnemyController は、自分自身が弾に当たったか、自分が弾を撃つか、という「個」の振る舞いに専念します。
  - これにより、100体エネミーがいても、管理ロジックは1箇所（Manager）で済むことを強調できます。

- 疎結合な衝突判定（Tagの活用）
  - PlayerController や EnemyController は、特定の相手クラスを直接参照するのではなく、「Tag（Enemy, PlayerBullet等）」 を見て判断しています。
  - これにより、弾の種類が増えても、既存のコードを大きく書き換えずに済む「拡張性」を教える良い材料になります。