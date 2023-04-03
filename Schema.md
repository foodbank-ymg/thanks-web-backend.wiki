# managers

管理者。フードバンク山口の運営者（個人）。

管理者LINEアカウントのフォローからレコードが作成/更新される。

ドキュメントIDも`id`とする。

| name | type | sample | note |
| --- | --- | --- | --- |
| id | string | m-XXXX | 管理者ID。`m-{ランダム文字列}`で決定。 |
| lineId | string | U06ff368f15aee841221e41c4ece767a９ | LINEID |
| name | string | 瀬川 | 氏名 |
| status | string | 投稿削除中 | ステータス |
| enable | boolean | true | 利用可否。followして名前登録完了でtrue, unfollow時はfalse |
| createdAt | timestamp | 2023年1月26日　8:48:00 UTC+9 | 作成日付 |

# recipientGroups

食糧受給団体。子ども食堂など。

別途スプレッドシートで管理しておき、レコードも手動で用意する。

ドキュメントIDも`id`とする。

| name | type | sample | note |
| --- | --- | --- | --- |
| id | string | rg-XXXX | 食糧受給団体ID |
| name | string | 〇〇子供食堂 | 団体名 |
| enable | boolean | true | 利用可否 |
| createdAt | timestamp | 2023年1月26日　8:48:00 UTC+9 | 作成日付 |

# recipients

食糧受給（団体）に所属する運営者個人。

管理者LINEアカウントのフォローからレコードが作成/更新される。

ドキュメントIDも`id`とする。

| name | type | sample | note |
| --- | --- | --- | --- |
| id | string | r-XXXX | 食糧受給運営者ID。`rm-{ランダム文字列}`で決定。 |
| recipientGroupId | string | rg-XXXX | 食糧受給団体ID。初回follow時に入力させて紐づける。 |
| lineId | string | U2e895cd5524df946e924c9c5be624e61 | LINEID |
| name | string | 原田 | 氏名 |
| status | string | 投稿タイトル作成中 | ステータス |
| enable | boolean | true | followで食糧受給団体ID確認/名前登録完了でtrue, unfollow時はfalse |
| createdAt | timestamp | 2023年1月26日　8:48:00 UTC+9 | 作成日付 |

# posts

TODO
