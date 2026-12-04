# 改善バックログ

予約数を増やすための施策リスト（2026-12-04 更新）。上から優先度順。
状態: 未着手 / 進行中 / 保留（クリニック確認待ち） / 完了
完了したら `docs/changelog.md` に記録してここから消す。
「相談」= デザインや文言が大きく変わるので、院長・上司と直接決める項目。

## A. Google・外部サービス（予約への効果が最も大きい）

| # | 施策 | 期待効果 | 状態 | メモ |
|---|---|---|---|---|
| A1 | Search Console に登録し sitemap.xml を送信。GA4 で `book_click` をキーイベントに設定 | 計測の土台・検索キーワードの把握 | 未着手 | docs/analytics/measurement-plan.md |
| A2 | Google ビジネスプロフィール（GBP）の予約リンクを IntakeQ に変更（haisha-yoyaku.jp の連携解除） | 予約の取りこぼし防止 | 未着手 | オーナー／管理者権限が必要 |
| A3 | GBP の営業時間をサイトと統一（9:00–17:00 か 9:30–18:00 か確定） | 来院・予約の混乱防止 | 保留 | 確定後にサイト・GBP・IntakeQ を同時に更新 |
| A4 | GBP の整備: 英語の説明文、カテゴリ（Dentist ほか）、写真、Website を UTM 付きURLに | 地図検索（"english speaking dentist near camp zama"）で上位表示 | 未着手 | `?utm_source=google&utm_medium=organic&utm_campaign=gbp` |
| A5 | Google の口コミを集める（来院後の IntakeQ 自動メールに口コミリンク、院内 QR） | 地図検索の順位とクリック率 | 未着手 | 本物の口コミのみ。謝礼と引き換えにしない |
| A6 | Apple Business Connect（Apple マップ）と Bing Places に登録 | iPhone・Bing 利用者からの来院 | 未着手 | 現在 Apple マップに医院の登録なし |
| A7 | 外部の英語医療機関リストへの掲載依頼（在日米国大使館の医療機関リスト、TRICARE 海外の歯科医リスト、Camp Zama の新着者向け案内・ACS など） | 信頼性のある被リンクと紹介 | 未着手 | 掲載条件は各窓口に確認 |
| A8 | IntakeQ の問診票に「How did you hear about us?」を追加 | どの経路が予約につながったか分かる | 未着手 | 手間が小さく効果が大きい |
| A9 | IntakeQ の予約完了を計測できるか確認（埋め込みウィジェット、GTM） | 予約数を正確に計測 | 未着手 | |

## B. サイトの修正（コードだけで直せる・小さめ）

| # | 施策 | 期待効果 | 状態 | メモ |
|---|---|---|---|---|
| B1 | title と description を CLAUDE.md の上限内に（Home の title 61字、Home の description 156字、About の description 162字） | 検索結果で文が切れない | 未着手 | |
| B2 | 構造化データの追加: Dentist に予約アクション（IntakeQ）・対応言語・Camp Zama 周辺、About に院長（Person）、各ページにパンくず、WebSite | 検索結果の表示が豊かになる | 未着手 | ページの内容と食い違わないこと |
| B3 | 使っていない画像を削除（dr-kaneshima.jpg, logo.png, partnership-banner.png） | 整理 | 未着手 | 削除の許可が必要 |
| B4 | ロゴ（logo-mark.png 62KB、全ページで使用）を SVG または WebP に。院長写真（109KB）を WebP にして srcset | 表示速度（特にスマホ） | 未着手 | |
| B5 | フォント（Lora / Poppins）を自サイトに置いて preload。Netlify の `_headers` で css・画像を長くキャッシュ | 表示速度 | 未着手 | |
| B6 | sitemap.xml の lastmod を更新して再送信 | 再クロール | 未着手 | 公開のたびに |
| B7 | IntakeQ の予約ページへ、治療ごとにサービスを選んだ状態でリンクできるか確認（Treatments の各カードから） | 予約までの手順が減る | 未着手 | IntakeQ の設定を確認 |
| B8 | スマホで地図のラベルが小さい（390px で 7〜8px 相当）→ スマホ用に大きい文字の地図にする | 道順が分かりやすい | 未着手 | |

## C. 新しいページ・内容（相談）

| # | 施策 | 期待効果 | 状態 | メモ |
|---|---|---|---|---|
| C1 | TRICARE ページ（直接請求の流れ、来院時に必要なもの、よくある質問） | "tricare dentist camp zama" など意図の強い検索 | 保留 | 内容はクリニックが確認 |
| C2 | 治療ごとの詳細ページ（Invisalign 無料相談、子ども、インプラント、ホワイトニング、Tooth jewelry） | 治療名での検索流入と予約率 | 未着手 | 各ページに title・FAQ・予約ボタン |
| C3 | 初めての方へ（New patients）ページ: 予約〜来院〜支払い〜保険請求の流れ | 予約前の不安解消 | 未着手 | FAQ から抜き出して1ページに |
| C4 | Home の文字量が減ったので、検索キーワード（English-speaking dentist / Camp Zama / TRICARE）を見出しやラベルに入れる | Home の検索順位維持 | 未着手 | 相談。今回の修正で Home の文章が大幅に減った |
| C5 | 院内・外観・入口の写真（道に迷わないための外観写真を優先） | 信頼・来院時の迷い防止 | 未着手 | docs/photo-shot-list.md |
| C6 | Google の口コミを Home に表示（本物のみ） | 信頼・予約率 | 未着手 | A5 のあと |
| C7 | スマホのヒーローを少し低くして、最初の画面で次の内容が見えるように | スクロール率 | 未着手 | 相談（デザイン変更） |
| C8 | Home の治療カードが見出しだけになったので、矢印などでリンクと分かるように | クリック率 | 未着手 | 相談（デザイン変更） |

## D. 確認待ち

| # | 内容 | 状態 | メモ |
|---|---|---|---|
| D1 | Home の治療カード「Cosmetic dentistry」に鉛筆の丸（2026-12-04 の上司の指摘）。意図を確認 | 保留 | フィラー（ヒアルロン酸）は医療広告ガイドラインの確認も |
| D2 | 院内の Office Policies の「ONLINE PAYMENT」を現状（院内で現金・カード）に合わせて修正 | 保留 | クリニック側の書類 |
| D3 | 医療広告ガイドラインの確認（「無料」相談、フィラー、治療の説明） | 保留 | 公開前に院長確認 |
