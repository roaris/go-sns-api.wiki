## ディレクトリ構成
```
.
├── Dockerfile
├── README.md
├── docker-compose.yml
├── go.mod
├── go.sum
├── handlers (APIのロジック部分を書く)
│   ├── auth.go
│   ├── post.go
│   └── user.go
├── httputils
│   └── context.go (contextを操作する関数を提供)
├── main.go (CORSの設定、ルーティングを行う)
├── middlewares (APIでの共通処理をハンドラとして提供)
│   └── auth.go (認証を行うミドルウェア)
├── models (DBのstruct定義、DB操作関数を提供)
│   ├── base.go (DBの初期化を行う)
│   ├── post.go
│   └── user.go
└── swagger
    ├── gen (Swaggerで自動生成した型 編集しない)
    │   ├── post.go
    │   ├── post_and_user.go
    │   ├── user.go
    │   └── user_update_request.go
    └── swagger.yaml (API定義 Stoplight Studioで編集)
```

## Swagger
- リクエスト、レスポンスの型は基本的にSwaggerで生成したものを使用する
- バリデーションは自動生成される`Validate`メソッドを使い、handlersの中で行う

## 命名
- ファイル名はスネークケース、変数名はキャメルケースを使用する
- 関数名は動詞+目的後(ex. `GetUser`)
- CRUD処理は、`CreateUser`, `GetUser`, `UpdateUser`, `DeleteUser`などと命名(handlers、models両方)