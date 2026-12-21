# Privacy Policy / プライバシーポリシー

**Effective Date / 発効日:** December 22, 2026 / 2026-12-22 (JST)

---

## 日本語

本ポリシーは、開発者が提供するAndroid/iOS向けの独立した試験演習アプリ
「生成AIパスポート 2027 模試」（以下「本アプリ」）に適用されます。本アプリは一般社団法人生成AI活用普及協会（GUGA）の
公開シラバスを参考に独自作成した非公式の学習支援アプリで、資格試験の学習者向けです。13歳未満の子供を対象としていません。
アプリ独自の利用者登録は不要です。AIや品質改善への協力を有効にしなくても、通常の問題演習を利用できます。

### 学習情報と技術情報

学習進捗、回答・結果、章別の正答率、演習の中断状態、文字サイズ等の設定、AI解説の同意状態を端末内に保存します。
利用可能な場合はFirebase Cloud Firestoreから問題・章の情報を読み取り、同梱の問題データも使います。
個人別の学習履歴（進捗・正答率・苦手分野）は、下記「問題品質改善への協力（任意）」を除き、外部へ送信しません。

起動時には、任意のAI利用とは別にFirebaseやアプリ証明サービスへ通信することがあります。
Firebaseやプラットフォームのサービスは、サービスの提供・運用・保護のため、アプリやリソースの識別情報、
IPアドレス、技術的な利用情報を処理する場合があります。App Checkは設定された証明提供元（AndroidはPlay Integrity、
iOSはApp Attest）に従い、端末・アプリの証明情報を用いて完全性を確認します。詳しくは
[Firebaseのプライバシー情報](https://firebase.google.com/support/privacy)、
[Googleのプライバシー情報](https://policies.google.com/privacy)、Appleサービスについては
[Appleのプライバシー情報](https://www.apple.com/legal/privacy/)をご確認ください。

### 問題品質改善への協力（任意・初期設定OFF）

利用者が設定で「協力する（ON）」を選んだ場合に限り、問題の品質改善のため、匿名の回答統計を
Firebase Cloud Firestoreへまとめて送信します。送信する内容は、試験ID、問題ID、問題の版番号と内容ハッシュ、
選択した選択肢の記号、初回／再回答の区分と前回の正誤、粗い習熟度帯、回答に要した時間（経過ミリ秒）、出題モード、アプリ版、プラットフォーム、言語、同意の版番号です。
氏名、メールアドレス、端末ID、広告ID、恒久的な利用者ID、正確な回答時刻、自由記述は送信しません。
協力はいつでもホーム画面からOFFにでき、OFFにすると端末内の未送信データを直ちに削除します。
送信済みの統計は個人を特定できない形で保存され、問題の正答率分析・誤答傾向の把握・解説の改善に利用します。

### 問題の報告（任意）

問題画面の報告ボタンから理由（例：正答に疑問、解説が分かりにくい）を選び「匿名レポートを送信」を押した場合に限り、
問題ID、問題の版番号と内容ハッシュ、理由コード、アプリ版、プラットフォームをFirebase Cloud Firestoreへ送信します。
自由記述や個人IDは送信しません。報告内容をクリップボードへコピーすることもできます。

### 任意のAI解説

AIへ質問を送信せずに演習できます。18歳以上であることを自己確認し、データ送信に同意した場合に限り、
表示中の問題文、選択肢、正答、解説、入力した質問（最大200文字）、最近の会話（最大12メッセージ、各最大700文字）を
Firebase AI Logic経由でGoogle AI/Geminiへ送信し、回答を生成します。
個人情報・機密情報・センシティブな情報を入力しないでください。AI回答には誤りがあり得ます。
同意の版番号を端末内に保存します。年齢確認のために生年月日の入力は求めません。同意はいつでも撤回できます。

GoogleによるAI入出力の利用・保持は、適用されるサービス・課金区分・地域によって異なります。
[Gemini APIの公式条件](https://ai.google.dev/gemini-api/terms)をご確認ください。
提供元での保持なしや、すべてのリクエストが提供元の処理対象から除外されるとは約束しません。
開発者は、ここに記載した既存のFirebase／Googleによる処理以外に、AI入出力を手動で保存・分析・共有しません。

### 広告・購入

本アプリは広告を表示しません。

有料コンテンツ（プレミアム版・買い切り）の購入機能が有効な場合は、Google Play または Apple が購入・支払情報を処理します。
本アプリは購入状態を有料コンテンツ（全問題およびAI解説の上限拡張）の利用権の判定に利用します。
Android の利用権キャッシュは購入署名の検証と購入の承認後にアプリ・商品に対応するマーカーのみを端末内の暗号化領域へ保存し、生の購入トークンや署名済み購入証明は保持しません（端末内での検証です）。iOS は StoreKit の利用権を使用します。
開発者はアプリ独自の支払画面でクレジットカード情報等を直接収集しません。実際の購入処理・ストア記録には各プラットフォームのポリシーが適用されます。

### 保持・削除・問い合わせ

端末内情報は、通常の利用に伴って更新・リセットされるほか、アプリのアンインストールやOSの管理操作で削除できます。
本アプリはOSのアプリデータ自動バックアップを無効にしています（Android）。
匿名の回答統計・問題報告は個人を特定できないため、個別の削除依頼に応じられない場合があります。
AIを使わない、または同意を取り消すことで将来の任意AI送信を止められますが、提供元が既に処理した情報の削除ではありません。

プライバシーへの質問・開発者へ直接提供した情報の削除依頼は musa561128@gmail.com へご連絡ください。
即時の削除や一定期限内の回答は保証しません。

合理的な安全対策を講じますが、絶対的な安全性は保証できません。本アプリは13歳未満の子供を対象としておらず、
13歳未満の子供から個人を特定できる情報を意図的に収集しません。取扱いに変更がある場合は本ページに反映します。

---

## English

This policy applies to "GenAI Passport 2027 Exam Prep" (生成AIパスポート 2027 模試) for Android and iOS, an
independent, unofficial exam-practice app created with reference to the public syllabus of the Generative AI
Utilization Guild Association (GUGA). The app is not directed to children under 13 and requires no account.

- **On-device data**: progress, answers/results, chapter accuracy, session state, preferences and AI consent status are stored locally. Questions are read from Firebase Cloud Firestore when available, with bundled content as fallback.
- **Technical data**: Firebase and App Check (Play Integrity on Android, App Attest on iOS) may process app identifiers, IP addresses and attestation information to deliver and protect their services.
- **Optional quality-improvement statistics (off by default)**: only if you turn it on, anonymous answer statistics (exam/question IDs, question revision and content hash, selected choice letter, first/repeat attempt class and previous outcome, coarse proficiency band, elapsed answer time in ms, quiz mode, app version, platform, locale, consent version) are sent in batches to Firestore. No name, email, device/advertising ID, persistent user ID, wall-clock timestamps or free text. Turning it off immediately deletes unsent data on the device.
- **Optional question reports**: when you tap "send anonymous report", the question ID, revision/content hash, reason code, app version and platform are sent. No free text or user ID.
- **Optional AI**: only for users who confirm they are 18+ and consent. The question, choices, correct answer, explanation, your question (≤200 chars) and recent conversation (≤12 messages, ≤700 chars each) are sent via Firebase AI Logic to Google AI/Gemini. Do not enter personal or confidential information. AI answers may be wrong. See the [Gemini API terms](https://ai.google.dev/gemini-api/terms).
- **No ads; optional one-time purchase**: the app displays no ads. If you purchase the optional one-time Premium upgrade, Google Play or Apple processes the payment and purchase records under their policies. On Android, after client-side signature verification and acknowledgment, the app stores only a local verified entitlement marker in encrypted preferences (no raw purchase tokens or signed receipts). On iOS, StoreKit entitlements are used. The developer does not collect payment card details directly.
- **Contact**: musa561128@gmail.com. Changes will be reflected on this page.
