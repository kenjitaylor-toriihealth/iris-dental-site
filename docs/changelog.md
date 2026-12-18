# サイト変更履歴

数値の変化と結び付けるため、サイトを変えたら新しいものを上に1行ずつ追加する。
形式: `- YYYY-MM-DD 内容（対象ページ）`

## 2026-12

- 2026-12-17 Access & hours に Torii Health（医科）の診療時間（月〜金 10:00–17:00・土 13:00–16:00・日 休）を併記。Access の営業時間表に「Medical / Torii Health」の行を追加し、見出しを「Dental care: …」に。お知らせ欄から Torii の新しいアクセスページ（toriihealth.org/access、同じ表で医科が先）へリンク。Home の Access & hours の表に医科の2行を追加。Home の診療時間が 12-04 の修正直後のコミット（96ad479）で 17:00 に戻っていたため 18:00 に再修正（表・フッター・構造化データ）。check_site.py の 17:00 チェックを Torii の 10:00–17:00 で誤検知しないように変更（access.html / index.html / css/site.css / tools/check_site.py）
- 2026-12-04 診療時間の終了を 17:00 → 18:00 に修正（全ページのフッター / Home / Access / FAQ / 構造化データ）
- 2026-12-04 改善バックログを更新（SEO・表示速度・スマホ・予約増の施策を整理）（docs/backlog.md）
- 2026-12-04 上司の指摘を反映（Home）: ヒーローの見出しを2行に（like home. を2行目）、リード文を短縮。Why の「Omotenashi in every detail」を削除。治療カードのタグと説明文を削除。保険カードの注記を「As of now, we only bill TRICARE directly. We do not accept Japanese health insurance.」に変更。院長紹介の経歴文を削除。Torii の見出しを「Medical & dental, in one location」に。駐車場を「(not validated)」に。地図の「P」を削除
- 2026-12-04 上司の指摘を反映（Treatments）: ホワイトニングの説明を短縮、「In our clinic」と予約帯（treatments-strip）を削除
- 2026-12-04 上司の指摘を反映（About）: ヒーローのリード文を削除、沿革と Why カードの「American physician」のリンクを外す
- 2026-12-04 上司の指摘を反映（FAQ）: 保険の回答を「We provide claim forms for … As of now, we only bill TRICARE directly.」に。電話番号を問い合わせ先に追加。変更・キャンセルからメールと $35 の文を削除。子ども・日本の保険・駐車場の回答を短縮（構造化データも更新）
- 2026-12-04 上司の指摘を反映（Access / Privacy / 全ページ）: Access のリード文から駐車場を削除、駐車場の説明を短縮、地図の「P」を削除。プライバシーポリシーの日本語名を削除し電話番号を追加。フッターの日本語名と「Medical and dental care together with Torii Health」を全ページで削除

## 2026-11

- 2026-11-27 支払い方法を修正: 受診当日に院内で現金またはクレジットカード（FAQ / プライバシーポリシー）
- 2026-11-27 保険の説明を修正: TRICARE は医院が直接請求、その他の保険は請求書類を作成して患者が提出（Home 保険カード / FAQ / プライバシーポリシー）
- 2026-11-27 ブログを削除（blog.html、posts/）。ナビ・フッター・sitemap から外し、旧URLはトップへ 301 転送
- 2026-11-27 FAQ に予約・支払いの規約を反映（家族は1人1アカウント、変更・キャンセルは24時間前・$35、10分以上の遅刻、保険請求は患者が提出、支払いは当日オンライン、TRICARE 現役家族は毎回10分前）。Home の保険カードにも支払いと請求の説明を追加
- 2026-11-27 プライバシーポリシーを規約に合わせて修正（保険の請求書類は患者が提出、支払いも IntakeQ 経由）
- 2026-11-27 地図ボタンを医院の Google マップ掲載ページに修正、Bing を Apple マップに変更。構造化データの座標を修正（Home / Access）
- 2026-11-27 Camp Zama Walk-In Gate（4番ゲート）から徒歩5分・300m を追記（Access / Home / FAQ）。FAQ に「初診は10分前」「問診票は IntakeQ」を追加
- 2026-11-27 駐車場の案内を修正: 提携駐車場なし、最寄りは D-Parking Sobudai 1-chome Daiichi（徒歩1分）（FAQ / Access / Home）
- 2026-11-20 院長の学位を DDS で確定（CLAUDE.md）
- 2026-11-20 CLAUDE.md、docs/（計測設計・月次レポートのテンプレート・バックログ）、tools/check_site.py を追加
- 2026-11-20 FAQ ページ（faq.html）、プライバシーポリシー（privacy.html）、404 ページを追加。ナビに FAQ を追加
- 2026-11-20 ブログ記事「Why Cleanings Every 6 Months Actually Matter」を公開（posts/cleanings-every-6-months.html）
- 2026-11-20 強み（Invisalign 無料相談＋3Dスキャン、CT・デジタルX線、個室3室）と対応米国保険リストを Home／Treatments に追加
- 2026-11-20 予約はオンラインのみの方針に合わせ、電話ボタンを「Insurance & FAQ」「FAQ」に置き換え（Home ヒーロー、スマホ下部バー）
- 2026-11-20 祝日の表記を「一部の祝日は診療。予約サイトで確認」に変更
- 2026-11-20 canonical、OGP 画像、sitemap.xml、robots.txt、構造化データ（Dentist / FAQPage / BlogPosting）を追加
- 2026-11-20 Google Tag Manager（GTM-TZVKB3WL）を全ページに設置。予約・電話クリックの計測を開始
- 2026-11-20 新デザイン（Style A “Feels like home”）でサイト全体をリニューアル。診療時間を火〜土 9:00–17:00 に統一、予約URLを IntakeQ に統一
