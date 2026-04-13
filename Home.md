クラス関連図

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