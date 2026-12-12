## ユーザープロフィール

## 要件

- ユーザーの氏名を管理する
- 氏名は履歴管理する

## データ構造

- User
    - ユーザーの不変な情報を管理する
- UserProfile
    - ユーザーの氏名を管理する
    - 氏名変更時は既存レコードを更新せず、新しい`Revision`のレコードを追加する
    - 最新の`Revision`のレコードを参照して、現在の氏名を取得する

```mermaid
---
title: ユーザープロフィール
---
erDiagram
    User ||--o{ UserProfile : has

    User {
        bigint Id PK
        datetime2(0) CreatedAt
    }

    UserProfile {
        bigint Id PK
        bigint UserId FK
        int Revision
        nvarchar(50) FamilyName
        nvarchar(50) GivenName
        datetime2(0) CreatedAt
    }
```

## サンプルデータ
