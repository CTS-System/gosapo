# 画面遷移図・相関図

## 目次
1. [全体画面遷移図](#1-全体画面遷移図)
2. [役割別画面アクセス図](#2-役割別画面アクセス図)
3. [日程調整フロー図](#3-日程調整フロー図)
4. [画面一覧と関係性](#4-画面一覧と関係性)
5. [データフロー図](#5-データフロー図)

---

## 1. 全体画面遷移図

```mermaid
graph TB
    Start([システム起動]) --> List[進行中日程調整一覧<br/>scheduling_list.html<br/>⭐初期画面]
    
    List --> |新規日程調整開始| Create[新規日程調整作成<br/>create_scheduling.html]
    List --> |スケジュール| Schedule[スケジュール表示<br/>schedule_view.html]
    List --> |詳細を見る| Detail{詳細画面}
    List --> |初期計画| Initial[初期計画<br/>initial_planning.html]
    
    Detail --> Individual[個別調整<br/>individual.html]
    Detail --> Coord[日程調整管理<br/>coordination.html]
    
    Create --> |ウィザード完了| Initial
    Initial --> |候補日程作成| Coord
    Coord --> |確定| List
    
    Schedule --> |講師別表示| ScheduleInstructor[講師別スケジュール]
    Schedule --> |全体表示| Display[全体スケジュール<br/>display_mock.html]
    
    List -.-> |サイドメニュー| Menu[共通メニュー]
    Schedule -.-> Menu
    Coord -.-> Menu
    Initial -.-> Menu
    Individual -.-> Menu
    
    style List fill:#e3f2fd,stroke:#1976d2,stroke-width:3px
    style Create fill:#fff3cd,stroke:#ffc107,stroke-width:2px
    style Schedule fill:#d4edda,stroke:#28a745,stroke-width:2px
    style Menu fill:#f0f0f0,stroke:#666,stroke-width:2px,stroke-dasharray: 5 5
```

---

## 2. 役割別画面アクセス図

```mermaid
graph LR
    subgraph CTS[CTSスタッフ]
        CTS1[進行中日程調整一覧]
        CTS2[新規日程調整作成]
        CTS3[初期計画]
        CTS4[日程調整管理]
        CTS5[個別調整]
        CTS6[スケジュール表示]
        CTS7[日程調整概要]
        CTS8[全体スケジュール]
    end
    
    subgraph Instructor[講師]
        I1[候補日程への回答<br/>instructor_response.html]
    end
    
    subgraph Student[受講生]
        S1[受講可能日時登録<br/>student_availability.html]
    end
    
    CTS1 -.-> |メール通知| I1
    CTS1 -.-> |メール通知| S1
    
    I1 -.-> |回答送信| CTS4
    S1 -.-> |登録送信| CTS3
    
    style CTS fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style Instructor fill:#d4edda,stroke:#28a745,stroke-width:2px
    style Student fill:#fff3cd,stroke:#ffc107,stroke-width:2px
```

---

## 3. 日程調整フロー図

```mermaid
sequenceDiagram
    participant CTS as CTSスタッフ
    participant System as システム
    participant Student as 受講生
    participant Instructor as 講師
    
    Note over CTS,Instructor: Phase 1: プロジェクト準備
    CTS->>System: 企業要件ヒアリング
    CTS->>System: 新規日程調整作成<br/>(create_scheduling.html)
    
    Note over CTS,Instructor: Phase 2: 可用性収集
    System->>Student: 可用性登録依頼メール送信
    Student->>System: 受講可能日時登録<br/>(student_availability.html)
    System->>CTS: 可用性収集完了通知
    
    Note over CTS,Instructor: Phase 3: 候補日程作成
    CTS->>System: 可用性マトリックス確認<br/>(initial_planning.html)
    CTS->>System: 候補日程作成
    
    Note over CTS,Instructor: Phase 4: 講師への確認
    System->>Instructor: 候補日程送信
    Instructor->>System: 可否回答<br/>(instructor_response.html)
    System->>CTS: 講師回答完了通知
    
    Note over CTS,Instructor: Phase 5: 最終調整・確定
    CTS->>System: 回答確認・調整<br/>(coordination.html)
    CTS->>System: 日程確定
    System->>Student: 確定日程通知
    System->>Instructor: 確定日程通知
```

---

## 4. 画面一覧と関係性

### 4.1 CTS画面の階層構造

```mermaid
graph TD
    Root[初期画面: scheduling_list.html]
    
    Root --> New[新規作成系]
    Root --> Manage[管理系]
    Root --> View[表示系]
    
    New --> Create[create_scheduling.html<br/>新規日程調整作成]
    
    Manage --> Initial[initial_planning.html<br/>初期計画]
    Manage --> Coord[coordination.html<br/>日程調整管理]
    Manage --> Individual[individual.html<br/>個別調整]
    Manage --> CoordMock[coordination_mock.html<br/>日程調整概要]
    
    View --> Schedule[schedule_view.html<br/>講師別スケジュール]
    View --> Display[display_mock.html<br/>全体スケジュール]
    
    Create -.-> |作成完了| Initial
    Initial -.-> |候補作成| Coord
    
    style Root fill:#1976d2,stroke:#0d47a1,color:#fff,stroke-width:3px
    style New fill:#fff3cd,stroke:#ffc107,stroke-width:2px
    style Manage fill:#d4edda,stroke:#28a745,stroke-width:2px
    style View fill:#d1ecf1,stroke:#17a2b8,stroke-width:2px
```

### 4.2 画面の機能マトリックス

| 画面名 | 一覧表示 | 新規作成 | 編集 | 詳細表示 | 検索/フィルター | 通知送信 |
|--------|---------|---------|-----|---------|----------------|---------|
| scheduling_list.html | ✅ | - | - | ✅ | ✅ | - |
| create_scheduling.html | - | ✅ | - | - | ✅ | ✅ |
| initial_planning.html | - | ✅ | ✅ | ✅ | - | - |
| coordination.html | ✅ | - | ✅ | ✅ | - | ✅ |
| individual.html | ✅ | - | ✅ | ✅ | ✅ | ✅ |
| schedule_view.html | ✅ | - | - | ✅ | ✅ | - |
| student_availability.html | - | ✅ | - | - | - | - |
| instructor_response.html | ✅ | - | ✅ | ✅ | - | - |

---

## 5. データフロー図

```mermaid
graph TB
    subgraph Input[データ入力]
        I1[企業要件<br/>by CTS]
        I2[受講生可用性<br/>by 受講生]
        I3[講師回答<br/>by 講師]
    end
    
    subgraph Process[処理・分析]
        P1[可用性マトリックス生成]
        P2[AI最適化分析]
        P3[候補日程生成]
        P4[競合チェック]
    end
    
    subgraph Storage[データベース]
        DB1[(projects)]
        DB2[(availability_submissions)]
        DB3[(lesson_candidates)]
        DB4[(candidate_responses)]
        DB5[(lessons)]
    end
    
    subgraph Output[画面表示]
        O1[進行中日程調整一覧]
        O2[スケジュール]
        O3[日程調整管理]
    end
    
    I1 --> DB1
    I2 --> DB2
    I3 --> DB4
    
    DB1 --> P1
    DB2 --> P1
    P1 --> P2
    P2 --> P3
    P3 --> DB3
    
    DB3 --> P4
    DB4 --> P4
    P4 --> DB5
    
    DB1 --> O1
    DB3 --> O1
    DB4 --> O1
    DB5 --> O2
    DB5 --> O3
    
    style Input fill:#fff3cd,stroke:#ffc107,stroke-width:2px
    style Process fill:#d1ecf1,stroke:#17a2b8,stroke-width:2px
    style Storage fill:#f8d7da,stroke:#dc3545,stroke-width:2px
    style Output fill:#d4edda,stroke:#28a745,stroke-width:2px
```

---

## 6. 状態遷移図（日程調整のステータス）

```mermaid
stateDiagram-v2
    [*] --> Draft: 新規作成
    Draft --> Collecting: 受講生へ送信
    Collecting --> Proposing: 可用性収集完了
    Proposing --> Awaiting: 講師へ送信
    Awaiting --> Finalizing: 講師回答受領
    Finalizing --> Confirmed: 確定
    Confirmed --> [*]
    
    Collecting --> Draft: 期限延長
    Awaiting --> Proposing: 候補変更
    Finalizing --> Awaiting: 再調整
    
    note right of Draft
        下書き状態
        create_scheduling.html
    end note
    
    note right of Collecting
        可用性収集中
        student_availability.html
    end note
    
    note right of Proposing
        候補日程提示中
        initial_planning.html
    end note
    
    note right of Awaiting
        講師回答待ち
        instructor_response.html
    end note
    
    note right of Finalizing
        最終調整中
        coordination.html
    end note
    
    note right of Confirmed
        確定済み
        schedule_view.html
    end note
```

---

## 7. サイドメニュー構造図

```mermaid
graph LR
    Menu[共通サイドメニュー]
    
    Menu --> M1[進行中日程調整一覧<br/>⭐初期画面]
    Menu --> M2[スケジュール]
    Menu --> M3[日程調整管理 旧]
    Menu --> M4[初期計画]
    Menu --> M5[個別調整]
    
    M1 -.-> L1[scheduling_list.html]
    M2 -.-> L2[schedule_view.html]
    M3 -.-> L3[coordination.html]
    M4 -.-> L4[initial_planning.html]
    M5 -.-> L5[individual.html]
    
    style Menu fill:#1976d2,stroke:#0d47a1,color:#fff,stroke-width:2px
    style M1 fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
```

---

## 8. 画面間のデータ受け渡し

```mermaid
graph TB
    subgraph "新規作成フロー"
        A[scheduling_list.html] -->|新規作成ボタン| B[create_scheduling.html]
        B -->|プロジェクトID| C[initial_planning.html]
        C -->|候補日程データ| D[coordination.html]
        D -->|確定完了| A
    end
    
    subgraph "詳細表示フロー"
        A2[scheduling_list.html] -->|プロジェクトID| E[individual.html]
        E -->|レッスンID| F[coordination.html]
    end
    
    subgraph "スケジュール表示フロー"
        A3[scheduling_list.html] -->|講師ID| G[schedule_view.html]
        G -->|レッスンID| H[個別レッスン詳細]
    end
    
    style A fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style A2 fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style A3 fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
```

---

## 9. 外部システムとの連携図

```mermaid
graph TB
    subgraph "GOSAPO 日程調整システム"
        Core[コアシステム]
    end
    
    subgraph "外部連携"
        Mail[メールシステム<br/>SendGrid/AWS SES]
        Calendar[カレンダー<br/>Google Calendar<br/>Outlook]
        Video[ビデオ会議<br/>Zoom]
        Notify[通知システム]
    end
    
    subgraph "ユーザー"
        CTS[CTSスタッフ]
        Inst[講師]
        Stud[受講生]
    end
    
    Core -->|日程調整依頼| Mail
    Core -->|確定日程登録| Calendar
    Core -->|会議室作成| Video
    Core -->|リマインダー| Notify
    
    Mail -->|通知| Inst
    Mail -->|通知| Stud
    Notify -->|アラート| CTS
    
    style Core fill:#1976d2,stroke:#0d47a1,color:#fff,stroke-width:3px
    style Mail fill:#d4edda,stroke:#28a745,stroke-width:2px
    style Calendar fill:#fff3cd,stroke:#ffc107,stroke-width:2px
    style Video fill:#d1ecf1,stroke:#17a2b8,stroke-width:2px
```

---

## 10. 画面別の主要機能一覧

### 📊 scheduling_list.html（初期画面）
**役割**: 全体の進捗管理とナビゲーションハブ

```mermaid
mindmap
  root((scheduling_list))
    統計表示
      進行中の調整数
      回答待ち数
      今月確定予定
      期限超過
    一覧表示
      カードビュー
      ステータス別色分け
      進捗バー
    フィルター
      ステータス
      企業
      講師
    アクション
      新規作成
      詳細表示
      リマインド送信
```

### 📅 schedule_view.html
**役割**: 講師別スケジュール管理

```mermaid
mindmap
  root((schedule_view))
    講師選択
      タブ切り替え
      複数講師対応
    稼働状況
      レッスン数
      稼働時間
      稼働率
    カレンダー
      月次表示
      確定/調整中/仮予約
    一覧表示
      確定済み一覧
      調整中一覧
```

### 🔧 create_scheduling.html
**役割**: 新規日程調整の作成

```mermaid
mindmap
  root((create_scheduling))
    Step1
      プロジェクト選択
      検索機能
    Step2
      調整タイプ
      対象レッスン数
      回答期限
    Step3
      対象者選択
      講師
      受講生
    Step4
      内容確認
      メッセージ入力
      送信
```

---

## 11. レスポンシブ対応とデバイス別表示

```mermaid
graph LR
    subgraph Desktop[デスクトップ表示]
        D1[サイドバー表示]
        D2[3カラムレイアウト]
        D3[詳細情報表示]
    end
    
    subgraph Tablet[タブレット表示]
        T1[サイドバー折りたたみ]
        T2[2カラムレイアウト]
        T3[簡略情報表示]
    end
    
    subgraph Mobile[モバイル表示]
        M1[ハンバーガーメニュー]
        M2[1カラムレイアウト]
        M3[最小限情報表示]
    end
    
    Desktop -.->|画面幅縮小| Tablet
    Tablet -.->|画面幅縮小| Mobile
    
    style Desktop fill:#d4edda,stroke:#28a745,stroke-width:2px
    style Tablet fill:#fff3cd,stroke:#ffc107,stroke-width:2px
    style Mobile fill:#d1ecf1,stroke:#17a2b8,stroke-width:2px
```

---

## 📝 図の見方

### 色の意味
- 🔵 **青系**: 初期画面・重要画面
- 🟢 **緑系**: 管理・表示系画面
- 🟡 **黄色系**: 新規作成・入力系画面
- 🔴 **赤系**: データベース・ストレージ
- ⚪ **グレー系**: 共通要素・メニュー

### 線の種類
- **実線 (→)**: 直接的な遷移・データフロー
- **点線 (-.->)**: 間接的な関連・参照
- **太線**: 主要フロー
- **細線**: 補助フロー

### 記号の意味
- **⭐**: 初期画面・重要機能
- **✅**: 実装済み機能
- **📧**: メール通知
- **🔄**: 双方向通信

---

## 🎯 推奨される画面確認順序

1. **scheduling_list.html** ⭐ 初期画面から全体を把握
2. **schedule_view.html** - 確定済みスケジュールを確認
3. **create_scheduling.html** - 新規作成フローを体験
4. **initial_planning.html** - 初期計画の機能を確認
5. **coordination.html** - 調整管理の詳細を確認
6. **student_availability.html** - 受講生視点で体験
7. **instructor_response.html** - 講師視点で体験

---

**Last Updated**: 2025年10月3日
**Version**: 1.0

