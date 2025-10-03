# 画面遷移図（簡易版）

## 🎯 3者の画面アクセス

```mermaid
graph TB
    subgraph CTS[CTSスタッフ - 8画面]
        List[📋 進行中日程調整一覧<br/>⭐初期画面]
        Create[➕ 新規日程調整作成]
        Schedule[📅 スケジュール]
        Initial[📊 初期計画]
        Coord[⚙️ 日程調整管理]
        Individual[📝 個別調整]
    end
    
    subgraph Instructor[講師 - 1画面]
        InstResp[✅ 候補日程への回答]
    end
    
    subgraph Student[受講生 - 1画面]
        StudAvail[📌 受講可能日時登録]
    end
    
    List -->|新規作成| Create
    List -->|表示| Schedule
    List -->|詳細| Individual
    Create -->|完了| Initial
    Initial -->|候補作成| Coord
    
    List -.->|メール送信| StudAvail
    List -.->|メール送信| InstResp
    
    StudAvail -.->|登録完了| Initial
    InstResp -.->|回答完了| Coord
    
    style List fill:#1976d2,stroke:#0d47a1,color:#fff,stroke-width:3px
    style Create fill:#fff3cd,stroke:#ffc107,stroke-width:2px
    style Schedule fill:#d4edda,stroke:#28a745,stroke-width:2px
    style StudAvail fill:#fff3cd,stroke:#ffc107,stroke-width:2px
    style InstResp fill:#d4edda,stroke:#28a745,stroke-width:2px
```

---

## 🔄 日程調整の基本フロー

```mermaid
sequenceDiagram
    participant C as CTSスタッフ
    participant S as 受講生
    participant I as 講師
    
    rect rgb(230, 242, 255)
    Note over C,I: ① 準備・可用性収集
    C->>S: 可用性登録依頼
    S->>C: 受講可能日時を登録
    end
    
    rect rgb(212, 237, 218)
    Note over C,I: ② 候補日程作成
    C->>C: 可用性分析
    C->>C: 候補日程作成
    end
    
    rect rgb(255, 243, 205)
    Note over C,I: ③ 講師確認
    C->>I: 候補日程送信
    I->>C: OK/NG/条件付きOK
    end
    
    rect rgb(209, 236, 241)
    Note over C,I: ④ 確定・通知
    C->>C: 最終調整
    C->>S: 確定日程通知
    C->>I: 確定日程通知
    end
```

---

## 📱 画面一覧（ファイル名付き）

### CTSスタッフ用

| # | 画面名 | ファイル名 | 役割 |
|---|--------|-----------|------|
| 1 | 進行中日程調整一覧 ⭐ | `scheduling_list.html` | 初期画面・全体管理 |
| 2 | スケジュール | `schedule_view.html` | 講師別スケジュール |
| 3 | 新規日程調整作成 | `create_scheduling.html` | 新規作成ウィザード |
| 4 | 初期計画 | `initial_planning.html` | 可用性分析・候補作成 |
| 5 | 日程調整管理 | `coordination.html` | 詳細管理 |
| 6 | 個別調整 | `individual.html` | 個別レッスン調整 |
| 7 | 日程調整概要 | `coordination_mock.html` | 概要表示 |
| 8 | 全体スケジュール | `display_mock.html` | 全体表示 |

### 講師用

| # | 画面名 | ファイル名 | 役割 |
|---|--------|-----------|------|
| 9 | 候補日程への回答 | `instructor_response.html` | OK/NG/条件付きOK回答 |

### 受講生用

| # | 画面名 | ファイル名 | 役割 |
|---|--------|-----------|------|
| 10 | 受講可能日時登録 | `student_availability.html` | 希望曜日・時間登録 |

---

## 🗺️ サイドメニュー構造（CTS画面共通）

```
┌─────────────────────────┐
│  進行中日程調整一覧 ⭐  │ → scheduling_list.html
├─────────────────────────┤
│  スケジュール            │ → schedule_view.html
├─────────────────────────┤
│  日程調整管理（旧）      │ → coordination.html
├─────────────────────────┤
│  初期計画                │ → initial_planning.html
├─────────────────────────┤
│  個別調整                │ → individual.html
└─────────────────────────┘
```

---

## 📊 ステータスの流れ

```mermaid
graph LR
    A[下書き] -->|送信| B[可用性収集中]
    B -->|完了| C[候補提示中]
    C -->|送信| D[講師回答待ち]
    D -->|回答受領| E[最終調整中]
    E -->|確定| F[確定済み]
    
    style A fill:#e0e0e0,stroke:#666
    style B fill:#fff3cd,stroke:#ffc107,stroke-width:2px
    style C fill:#d1ecf1,stroke:#17a2b8,stroke-width:2px
    style D fill:#ffdfc4,stroke:#fd7e14,stroke-width:2px
    style E fill:#d4edda,stroke:#28a745,stroke-width:2px
    style F fill:#1976d2,stroke:#0d47a1,color:#fff,stroke-width:3px
```

---

## 🎯 主要な画面遷移パターン

### パターン1: 新規作成からの完了まで

```
scheduling_list.html
    ↓ [新規日程調整開始]
create_scheduling.html
    ↓ [ウィザード完了]
initial_planning.html
    ↓ [候補日程作成]
coordination.html
    ↓ [日程確定]
scheduling_list.html
```

### パターン2: 詳細確認から調整

```
scheduling_list.html
    ↓ [詳細を見る]
individual.html
    ↓ [調整が必要]
coordination.html
    ↓ [戻る]
scheduling_list.html
```

### パターン3: スケジュール確認

```
scheduling_list.html
    ↓ [スケジュール]
schedule_view.html
    ↓ [講師タブ切り替え]
schedule_view.html
    ↓ [サイドメニュー]
scheduling_list.html
```

---

## 🌐 データの流れ

```mermaid
graph TD
    A[企業からの要件<br/>CTSがヒアリング] --> B[プロジェクト作成]
    B --> C[日程調整作成]
    C --> D[受講生へ依頼]
    D --> E[可用性収集]
    E --> F[候補日程作成]
    F --> G[講師へ送信]
    G --> H[講師回答]
    H --> I[最終調整]
    I --> J[日程確定]
    J --> K[全員に通知]
    
    style A fill:#f0f0f0,stroke:#666
    style B fill:#fff3cd,stroke:#ffc107
    style E fill:#fff3cd,stroke:#ffc107
    style H fill:#d4edda,stroke:#28a745
    style J fill:#1976d2,stroke:#0d47a1,color:#fff
```

---

## 📂 ファイル配置

```
scheduling/
├── scheduling_list.html          ⭐ 初期画面
├── schedule_view.html             新規作成
├── create_scheduling.html
├── initial_planning.html
├── coordination.html
├── coordination_mock.html
├── individual.html
├── display_mock.html
├── instructor_response.html       講師用
├── student_availability.html      受講生用
├── DB_DESIGN.md                   DB設計書
├── README.md                      プロジェクト概要
├── SCREEN_DIAGRAM.md              詳細図（本資料）
└── SCREEN_FLOW_SIMPLE.md          簡易図
```

---

## 🚀 クイックスタートガイド

### 1. 初めて確認する場合

```
scheduling_list.html を開く
    ↓
各カードを確認してステータスを理解
    ↓
サイドメニューで各画面を巡回
```

### 2. 新規作成フローを体験

```
scheduling_list.html
    ↓ [+ 新規日程調整開始]
create_scheduling.html
    ↓ 4ステップを進む
```

### 3. 受講生・講師の視点で体験

```
student_availability.html を開く
    ↓ 希望を入力
    
instructor_response.html を開く
    ↓ 候補に回答
```

---

## 💡 Tips

### 効率的な確認方法
1. まず `scheduling_list.html` で全体像を把握
2. サイドメニューから各機能に移動
3. 各画面のインタラクションを確認

### 開発時の注意点
- 初期画面は `scheduling_list.html`
- サイドメニューは全CTS画面で共通
- 講師・受講生画面はシンプルな構成

### ブラウザでの確認
- ダブルクリックでHTMLを開く
- F5キーでリロード
- ブラウザの戻るボタンで前の画面に

---

**Last Updated**: 2025年10月3日

