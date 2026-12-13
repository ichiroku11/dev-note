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

```sql
drop table if exists dbo.UserProfile;
drop table if exists dbo.[User];

-- ユーザー
create table dbo.[User] (
    Id bigint not null,
    CreatedAt datetime2(0) not null,

    constraint PK_User primary key (Id)
);

-- ユーザープロフィール
create table dbo.UserProfile (
    Id bigint not null,
    UserId bigint not null,
    Revision int not null,
    FamilyName nvarchar(50) not null,
    GivenName nvarchar(50) not null,
    CreatedAt datetime2(0) not null,

    constraint PK_UserProfile primary key (Id),
    constraint FK_UserProfile_User foreign key (UserId) references dbo.[User](Id),
    constraint UQ_UserProfile_UserId_Revision unique (UserId, Revision)
);

-- ユーザー
insert into dbo.[User] (
    Id, CreatedAt
)
values
    (1, '2026-01-01 09:00:00'),
    (2, '2026-02-01 09:00:00');

-- ユーザープロフィール
insert into dbo.UserProfile (
    Id, UserId, Revision, FamilyName, GivenName, CreatedAt
)
values
    (1, 1, 1, N'福井', N'太郎', '2026-01-01 09:00:00'),
    (2, 1, 2, N'石川', N'太郎', '2026-06-01 09:00:00'),
    (3, 2, 1, N'富山', N'花子', '2026-02-01 09:00:00');

-- 最新のプロフィールを取得
with LatestUserProfile
as(
    select
        *,
        row_number() over(partition by UserId order by Revision desc) as RowNumber
    from dbo.UserProfile
)
select
	UserId, FamilyName, GivenName
from LatestUserProfile
where RowNumber = 1;

/*
UserId	FamilyName	GivenName
1	石川	太郎
2	富山	花子
*/
```

### プロフィールを変更する（新しいプロフィールの追加する）

#### Revisionを取得してから追加する

※EF Coreを使う場合は、まずRevisionを取得してから追加することになるかなと

```sql
declare @userId bigint = 1;
declare @revision int;

select @revision = coalesce(max(Revision), 0) + 1
from dbo.UserProfile
where UserId = @userId;

insert into dbo.UserProfile (
    Id, UserId, Revision, FamilyName, GivenName, CreatedAt
)
output inserted.*
values (
    4, @userId, @revision, N'福井', N'太郎', '2026-12-01 09:00:00'
);
```

#### INSERT ... SELECTで追加する場合

```sql
declare @userId bigint = 1;

insert into dbo.UserProfile (
    Id, UserId, Revision, FamilyName, GivenName, CreatedAt
)
output inserted.*
select
    4, @userId, coalesce(max(Revision), 0) + 1, N'福井', N'太郎', '2026-12-01 09:00:00'
from dbo.UserProfile
where UserId = @userId;
```
