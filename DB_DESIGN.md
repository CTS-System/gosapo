# 3者間日程調整システム - データベース設計

## 概要
**CTS（運営）、講師、受講生**の3者間で日程調整を行うシステムのDB設計

### 日程調整の関係者
- **CTS**: 日程調整の運営・管理を行う。企業からの要件ヒアリングもCTSが実施
- **講師**: 候補日程に対して可否を回答
- **受講生**: 受講可能な曜日・時間帯を登録

**注**: 企業担当者は日程調整プロセスには直接参加せず、CTSが代理で要件を入力・管理

---

## 主要テーブル一覧

### 1. ユーザー・組織管理

#### `users` - ユーザー
| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| user_id | BIGINT | NOT NULL | PK, ユーザーID |
| email | VARCHAR(255) | NOT NULL | メールアドレス (UNIQUE) |
| password_hash | VARCHAR(255) | NOT NULL | パスワードハッシュ |
| user_type | ENUM | NOT NULL | 'cts_staff', 'instructor', 'client', 'student' |
| first_name | VARCHAR(100) | NOT NULL | 名 |
| last_name | VARCHAR(100) | NOT NULL | 姓 |
| phone | VARCHAR(20) | NULL | 電話番号 |
| timezone | VARCHAR(50) | NOT NULL | タイムゾーン (デフォルト: 'Asia/Tokyo') |
| language | VARCHAR(10) | NOT NULL | 言語設定 (デフォルト: 'ja') |
| is_active | BOOLEAN | NOT NULL | アクティブフラグ (デフォルト: TRUE) |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |

**INDEX**: `idx_users_email`, `idx_users_type`

---

#### `companies` - 企業情報
| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| company_id | BIGINT | NOT NULL | PK, 企業ID |
| company_name | VARCHAR(255) | NOT NULL | 企業名 |
| industry | VARCHAR(100) | NULL | 業種 |
| address | TEXT | NULL | 住所 |
| phone | VARCHAR(20) | NULL | 代表電話番号 |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |

---

#### `instructors` - 講師情報
| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| instructor_id | BIGINT | NOT NULL | PK, 講師ID |
| user_id | BIGINT | NOT NULL | FK → users.user_id |
| specialization | VARCHAR(255) | NULL | 専門分野 |
| experience_years | INT | NULL | 経験年数 |
| hourly_rate | DECIMAL(10,2) | NULL | 時給 |
| bio | TEXT | NULL | 自己紹介 |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |

**INDEX**: `idx_instructors_user_id`

---

### 2. 研修・プロジェクト管理

#### `projects` - 研修プロジェクト
| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| project_id | BIGINT | NOT NULL | PK, プロジェクトID |
| company_id | BIGINT | NOT NULL | FK → companies.company_id |
| project_name | VARCHAR(255) | NOT NULL | 研修名 |
| project_code | VARCHAR(50) | NOT NULL | プロジェクトコード (UNIQUE) |
| instructor_id | BIGINT | NULL | FK → instructors.instructor_id |
| start_date | DATE | NULL | 開始予定日 |
| end_date | DATE | NULL | 終了予定日 |
| total_lessons | INT | NOT NULL | 総レッスン数 |
| lesson_duration_minutes | INT | NOT NULL | 1回のレッスン時間（分） |
| lesson_frequency | ENUM | NOT NULL | 'weekly', 'biweekly', 'monthly', 'flexible' |
| delivery_mode | ENUM | NOT NULL | 'online', 'in_person', 'hybrid' |
| status | ENUM | NOT NULL | 'planning', 'scheduling', 'active', 'completed', 'cancelled' |
| cts_manager_id | BIGINT | NULL | FK → users.user_id (CTS担当者) |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |

**INDEX**: `idx_projects_company`, `idx_projects_instructor`, `idx_projects_status`

---

#### `project_participants` - 研修参加者（受講生）
| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| participant_id | BIGINT | NOT NULL | PK, 参加者ID |
| project_id | BIGINT | NOT NULL | FK → projects.project_id |
| user_id | BIGINT | NOT NULL | FK → users.user_id |
| department | VARCHAR(100) | NULL | 所属部署 |
| role | VARCHAR(100) | NULL | 役職 |
| enrollment_status | ENUM | NOT NULL | 'invited', 'confirmed', 'withdrawn' |
| joined_at | TIMESTAMP | NOT NULL | 参加日時 |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |

**INDEX**: `idx_participants_project`, `idx_participants_user`
**UNIQUE**: `unique_project_user` (project_id, user_id)

---

### 3. 日程調整管理

#### `scheduling_requests` - 日程調整リクエスト
| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| request_id | BIGINT | NOT NULL | PK, リクエストID |
| project_id | BIGINT | NOT NULL | FK → projects.project_id |
| request_type | ENUM | NOT NULL | 'initial', 'regular', 'makeup' |
| request_status | ENUM | NOT NULL | 'draft', 'collecting_availability', 'proposing', 'awaiting_responses', 'finalizing', 'confirmed', 'cancelled' |
| target_lesson_count | INT | NOT NULL | 対象レッスン数 |
| response_deadline | TIMESTAMP | NULL | 回答期限 |
| created_by | BIGINT | NOT NULL | FK → users.user_id |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |

**INDEX**: `idx_requests_project`, `idx_requests_status`

---

#### `availability_submissions` - 可用性提出（受講生のみ）
| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| submission_id | BIGINT | NOT NULL | PK, 提出ID |
| request_id | BIGINT | NOT NULL | FK → scheduling_requests.request_id |
| user_id | BIGINT | NOT NULL | FK → users.user_id (受講生) |
| submission_status | ENUM | NOT NULL | 'draft', 'submitted', 'updated' |
| submitted_at | TIMESTAMP | NULL | 提出日時 |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |

**INDEX**: `idx_availability_request`, `idx_availability_user`
**UNIQUE**: `unique_request_user` (request_id, user_id)

---

#### `availability_slots` - 可用時間スロット
| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| slot_id | BIGINT | NOT NULL | PK, スロットID |
| submission_id | BIGINT | NOT NULL | FK → availability_submissions.submission_id |
| day_of_week | INT | NOT NULL | 曜日 (0=日曜, 1=月曜, ..., 6=土曜) |
| start_time | TIME | NOT NULL | 開始時刻 |
| end_time | TIME | NOT NULL | 終了時刻 |
| preference_level | ENUM | NOT NULL | 'preferred', 'available', 'unavailable' |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |

**INDEX**: `idx_slots_submission`, `idx_slots_dow_time`

---

#### `unavailable_dates` - 参加不可日程
| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| unavailable_id | BIGINT | NOT NULL | PK, 不可日程ID |
| submission_id | BIGINT | NOT NULL | FK → availability_submissions.submission_id |
| start_date | DATE | NOT NULL | 開始日 |
| end_date | DATE | NOT NULL | 終了日 |
| reason | VARCHAR(255) | NULL | 理由 |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |

**INDEX**: `idx_unavailable_submission`, `idx_unavailable_dates`

---

### 4. レッスン・候補日程管理

#### `lessons` - レッスン
| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| lesson_id | BIGINT | NOT NULL | PK, レッスンID |
| project_id | BIGINT | NOT NULL | FK → projects.project_id |
| request_id | BIGINT | NULL | FK → scheduling_requests.request_id |
| lesson_number | INT | NOT NULL | レッスン番号 (第○回) |
| scheduled_date | DATE | NULL | 予定日 |
| start_time | TIME | NULL | 開始時刻 |
| end_time | TIME | NULL | 終了時刻 |
| delivery_mode | ENUM | NULL | 'online', 'in_person' |
| venue | VARCHAR(255) | NULL | 会場（対面時） |
| lesson_status | ENUM | NOT NULL | 'unscheduled', 'proposed', 'tentative', 'confirmed', 'completed', 'cancelled' |
| zoom_link | VARCHAR(500) | NULL | Zoomリンク |
| notes | TEXT | NULL | 備考 |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |

**INDEX**: `idx_lessons_project`, `idx_lessons_date`, `idx_lessons_status`

---

#### `lesson_candidates` - レッスン候補日程
| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| candidate_id | BIGINT | NOT NULL | PK, 候補ID |
| lesson_id | BIGINT | NOT NULL | FK → lessons.lesson_id |
| candidate_date | DATE | NOT NULL | 候補日 |
| start_time | TIME | NOT NULL | 開始時刻 |
| end_time | TIME | NOT NULL | 終了時刻 |
| delivery_mode | ENUM | NOT NULL | 'online', 'in_person' |
| venue | VARCHAR(255) | NULL | 会場 |
| priority | INT | NOT NULL | 優先度 (1が最優先) |
| is_selected | BOOLEAN | NOT NULL | 選択フラグ (デフォルト: FALSE) |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |

**INDEX**: `idx_candidates_lesson`, `idx_candidates_date`

---

#### `candidate_responses` - 候補日程への回答（講師）
| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| response_id | BIGINT | NOT NULL | PK, 回答ID |
| candidate_id | BIGINT | NOT NULL | FK → lesson_candidates.candidate_id |
| user_id | BIGINT | NOT NULL | FK → users.user_id (回答者) |
| response_type | ENUM | NOT NULL | 'ok', 'ng', 'conditional' |
| proposed_start_time | TIME | NULL | 提案開始時刻（条件付きOK時） |
| proposed_end_time | TIME | NULL | 提案終了時刻（条件付きOK時） |
| comment | TEXT | NULL | コメント |
| responded_at | TIMESTAMP | NOT NULL | 回答日時 |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |

**INDEX**: `idx_responses_candidate`, `idx_responses_user`

---

### 5. コミュニケーション管理

#### `messages` - メッセージ
| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| message_id | BIGINT | NOT NULL | PK, メッセージID |
| project_id | BIGINT | NOT NULL | FK → projects.project_id |
| request_id | BIGINT | NULL | FK → scheduling_requests.request_id |
| lesson_id | BIGINT | NULL | FK → lessons.lesson_id |
| sender_id | BIGINT | NOT NULL | FK → users.user_id |
| message_type | ENUM | NOT NULL | 'general', 'system', 'reminder', 'confirmation' |
| subject | VARCHAR(255) | NULL | 件名 |
| body | TEXT | NOT NULL | 本文 |
| sent_at | TIMESTAMP | NOT NULL | 送信日時 |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |

**INDEX**: `idx_messages_project`, `idx_messages_sender`

---

#### `message_recipients` - メッセージ受信者
| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| recipient_id | BIGINT | NOT NULL | PK, 受信者ID |
| message_id | BIGINT | NOT NULL | FK → messages.message_id |
| user_id | BIGINT | NOT NULL | FK → users.user_id |
| read_status | BOOLEAN | NOT NULL | 既読フラグ (デフォルト: FALSE) |
| read_at | TIMESTAMP | NULL | 既読日時 |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |

**INDEX**: `idx_recipients_message`, `idx_recipients_user`

---

### 6. 制約・要件管理

#### `project_constraints` - プロジェクト制約
| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| constraint_id | BIGINT | NOT NULL | PK, 制約ID |
| project_id | BIGINT | NOT NULL | FK → projects.project_id |
| constraint_type | ENUM | NOT NULL | 'preferred_weekday', 'preferred_time', 'blackout_period', 'venue_requirement', 'holiday_handling' |
| constraint_value | JSON | NOT NULL | 制約の詳細（JSONフォーマット） |
| priority | ENUM | NOT NULL | 'required', 'preferred', 'optional' |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |
| updated_at | TIMESTAMP | NOT NULL | 更新日時 |

**INDEX**: `idx_constraints_project`, `idx_constraints_type`

**JSONフォーマット例**:
```json
// preferred_weekday
{"weekdays": [2, 3, 4], "note": "火・水・木曜日を希望"}

// preferred_time
{"start_time": "17:30", "end_time": "19:00"}

// blackout_period
{"start_date": "2025-08-15", "end_date": "2025-08-20", "reason": "夏季休暇"}

// venue_requirement
{"venue_name": "大阪本社", "available_start": "18:00", "available_end": "20:00"}

// holiday_handling
{"policy": "reschedule", "note": "祝日は振替実施"}
```

---

### 7. 通知管理

#### `notifications` - 通知
| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| notification_id | BIGINT | NOT NULL | PK, 通知ID |
| user_id | BIGINT | NOT NULL | FK → users.user_id |
| notification_type | ENUM | NOT NULL | 'scheduling_request', 'response_reminder', 'schedule_confirmed', 'schedule_changed', 'lesson_reminder' |
| title | VARCHAR(255) | NOT NULL | タイトル |
| message | TEXT | NOT NULL | メッセージ |
| related_entity_type | VARCHAR(50) | NULL | 関連エンティティ種別 |
| related_entity_id | BIGINT | NULL | 関連エンティティID |
| is_read | BOOLEAN | NOT NULL | 既読フラグ (デフォルト: FALSE) |
| read_at | TIMESTAMP | NULL | 既読日時 |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |

**INDEX**: `idx_notifications_user`, `idx_notifications_read`

---

### 8. 監査・履歴管理

#### `audit_logs` - 監査ログ
| カラム名 | 型 | NULL | 説明 |
|---------|-----|------|------|
| log_id | BIGINT | NOT NULL | PK, ログID |
| user_id | BIGINT | NULL | FK → users.user_id |
| action | VARCHAR(100) | NOT NULL | アクション ('create', 'update', 'delete', etc.) |
| entity_type | VARCHAR(50) | NOT NULL | エンティティ種別 |
| entity_id | BIGINT | NULL | エンティティID |
| old_value | JSON | NULL | 変更前の値 |
| new_value | JSON | NULL | 変更後の値 |
| ip_address | VARCHAR(45) | NULL | IPアドレス |
| user_agent | VARCHAR(500) | NULL | ユーザーエージェント |
| created_at | TIMESTAMP | NOT NULL | 作成日時 |

**INDEX**: `idx_audit_user`, `idx_audit_entity`, `idx_audit_created`

---

## ER図の主要な関係性

```
companies ─────┐
               ├──< projects >──┬──< scheduling_requests >──< availability_submissions >──< availability_slots
instructors ───┘                │                                                          └──< unavailable_dates
                                │
                                ├──< project_participants
                                │
                                ├──< lessons >──< lesson_candidates >──< candidate_responses
                                │
                                ├──< project_constraints
                                │
                                └──< messages >──< message_recipients

users ────────────────┬──< instructors
                      ├──< project_participants
                      ├──< availability_submissions
                      ├──< candidate_responses
                      ├──< messages (sender)
                      ├──< message_recipients
                      └──< notifications
```

---

## データフロー概要

### 1. 初期日程調整フェーズ
1. **CTS**が企業から要件をヒアリングし、`projects` + `project_constraints` を作成
2. **CTS**が `scheduling_requests` (request_type='initial') を作成
3. **受講生**が `availability_submissions` + `availability_slots` を登録
4. **CTS**が可用性を分析し、`lessons` + `lesson_candidates` を作成
5. **講師**が `candidate_responses` で回答
6. **CTS**が `lessons` を確定 (lesson_status='confirmed')

### 2. 定期的な日程調整フェーズ
1. CTSが `scheduling_requests` (request_type='regular') を作成
2. 同様に候補提示→回答→確定のフロー

### 3. 補講・振替フェーズ
1. CTSが `scheduling_requests` (request_type='makeup') を作成
2. 同様のフロー

---

## インデックス戦略

### 頻繁に検索されるクエリパターン
1. **プロジェクト単位での検索**: `idx_*_project`
2. **ユーザー単位での検索**: `idx_*_user`
3. **日付範囲での検索**: `idx_lessons_date`, `idx_candidates_date`
4. **ステータスでのフィルタリング**: `idx_*_status`

---

## パフォーマンス考慮事項

### 1. 可用性マトリックス生成
- `availability_slots` を曜日・時間帯でグループ化
- 参加者が多い場合は集計テーブルを別途用意

### 2. 候補日程の自動生成
- `availability_slots` と `project_constraints` を結合
- キャッシュを活用

### 3. 通知の一括送信
- バックグラウンドジョブで処理
- `notifications` テーブルへの一括INSERT

---

## セキュリティ考慮事項

### 1. アクセス制御
- 各ユーザーは自分の関連プロジェクトのみアクセス可能
- ロールベースアクセス制御 (RBAC)

### 2. データ保護
- 個人情報 (PII) の暗号化
- 監査ログによる操作履歴の記録

### 3. API レート制限
- ユーザーごとのリクエスト制限

---

## スケーラビリティ

### 1. 読み取りスケーリング
- レプリケーションによる読み取り分散
- キャッシュ層 (Redis) の活用

### 2. 書き込みスケーリング
- シャーディング（企業ID or プロジェクトIDベース）

### 3. データアーカイブ
- 完了したプロジェクトは別テーブルへアーカイブ

---

## 推奨技術スタック

### データベース
- **PostgreSQL 14+**: JSON型、複雑なクエリ、トランザクション対応
- または **MySQL 8.0+**: JSON型、パフォーマンス最適化

### キャッシュ
- **Redis**: セッション管理、可用性マトリックスのキャッシュ

### メッセージキュー
- **RabbitMQ** or **AWS SQS**: 通知の非同期送信

### バックエンド
- **Node.js (NestJS)** or **Python (Django/FastAPI)** or **Ruby on Rails**

---

## マイグレーション戦略

### フェーズ1: 基本機能
- users, companies, instructors, projects
- lessons, lesson_candidates

### フェーズ2: 日程調整機能
- scheduling_requests, availability_submissions, availability_slots
- candidate_responses

### フェーズ3: コミュニケーション
- messages, message_recipients, notifications

### フェーズ4: 高度な機能
- project_constraints, audit_logs

---

## 補足資料

### よくある質問 (FAQ)

**Q: タイムゾーンはどう扱う？**
A: 全ての日時は UTC で保存し、表示時にユーザーのタイムゾーンに変換。`users.timezone` を参照。

**Q: 定期的なスケジュールの繰り返しは？**
A: `projects.lesson_frequency` で基本パターンを定義。個別の `lessons` レコードで具体的な日時を管理。

**Q: キャンセル・変更履歴は？**
A: `audit_logs` で全ての変更を記録。必要に応じて `lesson_history` テーブルを追加可能。

---

以上が3者間日程調整システムのデータベース設計です。

