# stations
拠点。フードバンク山口の県内の〇〇ステーションです。

別途スプレッドシートで管理しておき、レコードも手動で用意する。

ドキュメントIDも`id`とする。

| name | type | sample | note |
| --- | --- | --- | --- |
| id | string | s-XXXX | 拠点ID。`s-{連番}`で決定。 |
| name | string | 山口ST | 山口ステーションの略称を入れておく |
| createdAt | timestamp | 2023年1月26日　8:48:00 UTC+9 | 作成日付 |

# managers

管理者。フードバンク山口の運営者（個人）。

管理者LINEアカウントのフォローからレコードが作成/更新される。

ドキュメントIDも`id`とする。

| name | type | sample | note |
| --- | --- | --- | --- |
| id | string | m-XXXX | 管理者ID。`m-{ランダム文字列}`で決定。 |
| stationId | string | s-XXXX | 所属する拠点ID。外部キーに相当。 |
| lineId | string | U06ff368f15aee841221e41c4ece767a９ | LINEID |
| name | string | 瀬川 | 氏名 |
| status | string | 投稿削除中 | ステータス |
| enable | boolean | true | 利用可否。followして名前登録完了でtrue, unfollow時はfalse |
| createdAt | timestamp | 2023年1月26日　8:48:00 UTC+9 | 作成日付 |

# recipientGroups

受給団体。子ども食堂など。

別途スプレッドシートで管理しておき、レコードも手動で用意する。

ドキュメントIDも`id`とする。

| name | type | sample | note |
| --- | --- | --- | --- |
| id | string | rg-XXXX | 食糧受給団体ID |
| stationId | string | s-XXXX | 所属する拠点ID。外部キーに相当。 |
| name | string | 〇〇子供食堂 | 団体名 |
| enable | boolean | true | 利用可否 |
| createdAt | timestamp | 2023年1月26日　8:48:00 UTC+9 | 作成日付 |

# recipients

受給者。受給団体に所属/運営する人。（個人）

管理者LINEアカウントのフォローからレコードが作成/更新される。

ドキュメントIDも`id`とする。

| name | type | sample | note |
| --- | --- | --- | --- |
| id | string | r-XXXX | 食糧受給運営者ID。`rm-{ランダム文字列}`で決定。 |
| stationId | string | s-XXXX | 所属する拠点ID。外部キーに相当。 |
| recipientGroupId | string | rg-XXXX | 食糧受給団体ID。初回follow時に入力させて紐づける。 |
| lineId | string | U2e895cd5524df946e924c9c5be624e61 | LINEID |
| name | string | 原田 | 氏名 |
| status | string | 投稿タイトル作成中 | ステータス |
| enable | boolean | true | followで食糧受給団体ID確認/名前登録完了でtrue, unfollow時はfalse |
| createdAt | timestamp | 2023年1月26日　8:48:00 UTC+9 | 作成日付 |

# posts

投稿。

| name | type | sample | note |
| --- | --- | --- | --- |
| id | string | rg-XXXX-230610-112233 | 投稿ID。`{受給団体ID}-{タイムスタンプ}`で決定。 |
| stationId | string | s-XXXX | 所属する拠点ID。外部キーに相当。 |
| recipientGroupId | string | rg-XXXX | 受給団体ID。 |
| recipientGroupName | string | 〇〇子供食堂 | 受給団体名。 |
| recipientId | string | r-XXXX | 受給者ID。 |
| approvedManagerId | string | m-XXXX | 投稿を承諾した管理者ID。 |
| rejectedManagerId | string | m-XXXX | 投稿を却下した管理者ID。 |
| status | string | 後述↓ | 各種ステータス |
| subject | string | 子供食堂からのお礼 | 主題、20文字以内（仮） |
| body | string | かくかくしかじか | 本文、200文字以内（仮） |
| images | array[string] | ["/p-YYmmdd-HHMMSS_AbCdEfGhIjKlMnOpQrStuVwXyz.jpg"] | GCSのパス配列（パスは投稿ID＋長いランダム文字列） |
| feedback | string | 〇〇を修正してください | 差し戻し/削除した時の伝達メモ |
| isRecipientWorking | boolean | true | 作業中（完了前のフェーズ）のフラグ |
| createdAt | timestamp | 2023年3月26日　8:48:00 UTC+9 | 作成日付 |
| approvedAt | timestamp | 2023年3月28日　15:15:00 UTC+9 | 承認日付 |
| rejectedAt | timestamp | 2023年3月28日　15:15:00 UTC+9 | 却下日付 |
| publishedAt | timestamp | 2023年3月28日　15:20:00 UTC+9 | 公開日付 |

## postsのstatus遷移

主題入力→本文入力→画像添付→送信確認→レビュー（←差し戻し）→公開