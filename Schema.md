# managers

管理者。フードバンク山口の運営者（個人）。

ドキュメントIDも`id`とする。
| name | type | sample | note |
| --- | --- | --- | --- |
| id | string | managerID |  |
| lineId | string | LINEID |  |
| name | string | 氏名 |  |
| status | string | 投稿削除 |  |
| enable | boolean | true | followで名前登録完了時に |
| createdAt | timestamp | 2023年1月26日　8:48:00 UTC+9 |  |

# recipients

食糧受給団体。子ども食堂など。

ドキュメントIDも`rid`とする。
| name | type | sample | note |
| --- | --- | --- | --- |
| rid | string | r1000 |  |
| name | string | 子供食堂防府 |  |

# recipientMembers

食糧受給団体に所属する個人。

ドキュメントIDも`rmid`とする。
| name | type | sample | note |
| --- | --- | --- | --- |
| name | string | 氏名 |  |

# posts

食糧受給団体に所属する個人。

ドキュメントIDも`pid`とする。
| name | type | sample | note |
| --- | --- | --- | --- |
| name | string | 氏名 |  |