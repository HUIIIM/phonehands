<!-- SPDX-License-Identifier: MIT -->

# PhoneHands

AI エージェント開発者のためのスマートフォン制御フレームワーク：2 つのエンジンの上に 1 つの Action インターフェースを置き、読み取りは API 経由（高速）、タップは実機で実行（リアル）。API が失敗すると Router がタスクをデバイスエンジンへ引き渡し、結果に degraded（劣化）マークを付けます。

| | |
|---|---|
| ステータス | Phase 1 · v0.1.0、未リリース — モック検証済み；iOS Simulator / Android Emulator のプロトコルチェーンは GitHub Actions で検証済み（手動＋週次）；実機リテスト（ゲート 4b）はハードウェア待ち |
| デプロイ | セルフホスト：Node 22+ モノレポ（npm workspaces）；iOS デバイスには Mac + Xcode + USB 接続の iPhone が必要；Android ヘルパー APK は開発中 |
| ライブデモ | 該当なし — ローカルライブラリとスクリプトであり、ホスト型サービスではありません；ローカルのモックデモは [`examples/dual-demo`](./examples/dual-demo) |
| インターフェース | TypeScript ライブラリ（`@phonehands/core` 統一 Action インターフェース）· コマンドラインスクリプト（環境ドクター、リモートトポロジ） |
| ライセンス | MIT（[LICENSE](LICENSE)） |
| 言語 | [简体中文](./README.md) · [English](./README.en.md) · 日本語 |
| 連絡先 | セキュリティ：[SECURITY.md](SECURITY.md)（非公開報告）· プロダクト：[vertciti.com](https://vertciti.com) |

![PhoneHands の劣化デモ：API が 403 を返し、Router がデバイスエンジンへ切り替える（8 秒、実コードパス、ローカルサービス＋モックデータ）](https://raw.githubusercontent.com/HUIIIM/phonehands/main/docs/assets/phonehands-demo-v2.gif)

デモ録画（8 秒 GIF、ローカルサービスとモックデータに対する実コードパス）；その他のプロダクト画像は [docs/assets](./docs/assets) にあります。

## 概要

エージェントがスマートフォンを操作する方法は 2 つあります。アプリの HTTP エンドポイントを呼ぶ方法は高速ですが、アプリのアップデートで壊れます。実際の画面をタップする方法は遅い代わりに、人がスマートフォンを使う操作に近くなります。PhoneHands はこの両方を 1 つの統一 Action インターフェースの背後に置きます。読み取りはデフォルトで API エンジンへ向かい、API が 403/429/タイムアウトを返すと Router が同じタスクをデバイスエンジンへ移します。すべての結果には `backend` と `degraded` フィールドが付くため、劣化が黙って起きることはありません。

録画されたシナリオ：Hinge のエンドポイントが 403 を返した後、デバイスエンジンが引き継ぎ、20 件のマッチをすべて読み切りました。

初日から、スマートフォンなしでモック劣化デモをビルド・テスト・実行できます。Mac と iPhone があれば、コマンド 1 つでスマートフォンをセルフホストのリモートエンドポイントにできます。

## 機能一覧

| Action | 内容 | エンジン | 証跡 |
|--------|--------------|--------|----------|
| `read` / `likes_received` / `matches` / `chat_messages` | Hinge のいいね、マッチ、チャットの構造化 JSON 読み取り | API エンジン（読み取り専用、コンパイル時にロック） | `adapters/hinge` モックテスト |
| `observe` | アクセシビリティツリー優先、スクリーンショットへのフォールバック | デバイスエンジン | `packages/device-backend` モック WDA テスト |
| `tap` / `swipe` / `type` / `press_home` / `screenshot` / `launch_app` | 実機でのタップ、スワイプ、入力 | デバイスエンジン | 同上；loopback のみであることをアサート |
| 自動劣化 | API 403/429/タイムアウト → デバイスが引き継ぎ、`degraded:true` をマーク | Router | `@phonehands/core` 障害注入テスト |
| ワンコマンド・リモートトポロジ | Mac 側のコマンド 1 つ → スマートフォンがリモートエンドポイントに（セルフホスト、サードパーティのクラウドなし） | スクリプト | `scripts/remote-topology/test-mock.sh` |
| 環境ドクター | `phonehands-doctor.sh` が node/npm/WDA 署名/トンネルを読み取り専用でチェック；FAIL にはそれぞれ修正方法が付きます | スクリプト | 読み取り専用、何も変更しません |

エンジン別：

| Action | API エンジン | iOS デバイスエンジン | Android デバイスエンジン |
|--------|------------|-------------------|-----------------------|
| `read` / `likes_received` / `matches` / `chat_messages` | 対応（読み取り専用） | — | — |
| `observe` | — | 対応（ツリー優先＋スクリーンショットへのフォールバック） | プロトコル凍結済み；デバイス検証はゲート 4b 待ち |
| `tap` / `swipe` / `type` / `press_home` / `screenshot` / `launch_app` | — | 対応 | プロトコル凍結済み；デバイス検証はゲート 4b 待ち |

Action は `@phonehands/core` で定義され、機能表は各パッケージの `capabilities.ts` にあります。

## クイックスタート

```bash
git clone https://github.com/HUIIIM/phonehands.git && cd phonehands
npm install && npm run build && npm test
cd examples/dual-demo && npm test       # モック劣化デモ、スマートフォン不要
```

**ゼロリスクで試す（モックデータ、認証情報不要）**：完全な劣化デモはスマートフォンもアカウントもなしにローカルで実行できます：

```bash
node examples/dual-demo/dist/dual-demo.js --fake
# または： cd examples/dual-demo && npm test
```

本番相当の証跡（実機でのゲート 4b リテスト）はハードウェア待ちであり、モック結果を実機結果として提示することはありません。

### 前提条件

| 用途 | 要件 |
|------|------|
| ローカル開発（スマートフォンなし） | node 22+、npm、git；`bash scripts/phonehands-doctor.sh` で一括チェック |
| iOS 実機 | Mac + Xcode + USB 接続の iPhone（WDA は自分の Apple ID で署名、スマートフォンのロック解除は手動） |
| Android 実機 | ヘルパー APK のサイドロード（ソースは `packages/android-helper`、開発中）＋ エージェントから到達可能な relay URL |

デバイスのセットアップ：[docs/getting-started.md](./docs/getting-started.md)。

### ワンコマンド・リモートトポロジ

Mac：`bash scripts/remote-topology/setup.sh`（チェック → 依存関係 → WDA ソース → 署名 → USB フォワーディング → トンネル → エンドポイント出力）。Android：ヘルパー APK（開発中）＋ `PHONEHANDS_RELAY_URL`。
技術者でない運用者向けマニュアル：`scripts/remote-topology/DEPLOY.md`。Mac がない場合はモックを実行：`bash scripts/remote-topology/test-mock.sh`。

### コード例

**読み取り**（モック、スマートフォン不要）

```ts
// adapters/hinge/tests/hinge-adapter.test.ts
const hinge = new HingeApiAdapter({ baseUrl: mock.url, locale: { language: "en-US", region: "US" } });
const likes = await hinge.likes_received({ limit: 20 }); // { ok, backend, latency_ms, degraded, evidence }
```

**見る＋タップ**（デバイスエンジンのリンクが必要）

```ts
const tree = await wda.observe();                 // ツリー優先；使えない場合はスクリーンショットへフォールバック
const pt = screenshotToTapPoint(shot, box, geom); // 呼び出し側が正規化ボックスを渡す → WDA 座標
await wda.tap(pt.x, pt.y);                        // 1 回だけ試行；タイムアウト時に再実行しない
```

**劣化デモ**（モック、スマートフォン不要）

```bash
cd examples/dual-demo && npm test
# シナリオ：20 件のマッチを読む → API 403 を注入 → デバイスが引き継ぎ、envelope に degraded:true
```

### AI アシスタントにインストールさせる

お使いの AI アシスタントに次を貼り付けてください：

```text
あなたは私の PhoneHands デプロイ担当アシスタントです。まずこのリポジトリの README.md を読み、次を実行してください：
1) bash scripts/phonehands-doctor.sh（読み取り専用チェック）；
2) npm install；3) npm run build；4) npm test（全てグリーンでなければ完了とみなさない）；
5) Mac + iPhone がある場合のみ：bash scripts/remote-topology/test-mock.sh。
すべて合格したら READY とだけ返答し、WARN はすべて列挙してください。
詰まったら docs/troubleshooting.md を確認してください。
レッドライン：Apple ID / パスワード / トークンは私の手または環境変数経由のみ — ファイルやログには決して入れないこと。
```

## アーキテクチャ

```mermaid
graph LR
    Agent[Agent] --> API[Unified Action Interface]
    API --> Router{Router}
    Router -->|reads, fast| APIE[API engine<br/>reverse-engineered HTTP]
    Router -->|writes, real| DEVE[Device engine<br/>WDA / Android helper]
    APIE --> Phone[Phone]
    DEVE --> Phone
    Router -.->|API 403/429/timeout| DEVE
```

- **デュアルエンジン＋自動劣化**：読み取りは API、書き込みはデバイス経由。各結果の `degraded` フィールドがフォールバックの発生を示します。`degradeAfterFaults` は設定可能：デモでは 4xx が 1 回で切り替わりますが、本番では 3 回（デバウンス）を推奨します。
- **読み取り専用はコンパイル時のスイッチ**：読み取り専用ビルドには書き込みメソッドが存在しません。書き込みを有効化するには再コンパイルが必要です。
- **不確実なアクションを再実行しない**：タイムアウトまたは切断された書き込みは `evidence.uncertain=true` を返します。Router が次のステップを決め、盲目にリトライすることは決してありません（no-auto-replay ルール）。
- **デフォルトで loopback のみ**：デバイスリンクは loopback 以外のアドレスを拒否し、テストでアサートされています。

詳細：[docs/architecture.md](./docs/architecture.md)。

## セキュリティとコンプライアンス

- **自分のアカウント専用。** API エンジンはリバースエンジニアリングした HTTP クライアントを使うため、プラットフォームの利用規約上はグレーゾーンに位置します。API エンジンには書き込みメソッドが一切なく、読み取り専用ビルド（`PHONEHANDS_READ_ONLY=1`）ではデバイスの状態を変えるすべてのアクションが除外されます。
- **監査と切断。** 完全な監査ログとワンキー切断。
- **認証情報はフレームワークが扱わず、保存しません。** パスワードや OTP には決して触れません（一時停止 → あなたがスマートフォンで完了 → 再開）；セッションファイルは 0600、原子的に書き込まれ、厳格な権限ゲートの背後で zod 検証されます；OTP はエコーなし TTY 経由のみ；ログは全経路で秘匿化されます。
- **テレメトリゼロ。** セルフホストで、何も送信されません（[ANALYTICS.md](./ANALYTICS.md)）。リモートトポロジはデフォルトでセルフホストの headscale を使い、ヘルスチェックの relay パス検証はサードパーティのクラウド relay ドメインを不合格にします。
- **脱獄・root 化なし。** iOS は WDA（自分の Apple ID で署名）を使い、Android はヘルパー APK（アクセシビリティ / 画面録画の権限、`packages/android-helper/PROTOCOL.md` に記載）を使います。

脆弱性は [SECURITY.md](SECURITY.md) の記載に従い非公開で報告してください。

## ステータスと制限

v0.1.0、未リリース。このリポジトリは公開されています（コンプライアンスレビュー後に公開）が、すべての npm パッケージは `private: true` です。`main` へのすべての push とすべての pull request で `.github/workflows/ci.yml` が実行されます（lockfile インストール、tsc ビルド、全モックテストスイート、読み取り専用ビルドのテスト、`npm audit` high 以上）；iOS Simulator と Android Emulator のプロトコルチェーンは手動＋週次で実行されます。

**現在未対応**：API 書き込み（Phase 2）；WeChat のような自前描画 UI への精密なターゲティング；無料 Apple ID の署名は 7 日で期限切れとなり再署名が必要； iOS の真のクロスネットワーク無線接続（Apple のプラットフォーム上の制限であり、約束しません。現在の経路は Mac ＋予備 iPhone の固定トポロジ）；MCP サーバー（存在しません）。

### 証跡バックログ

| 主張 | ステータス | 証跡の予定 |
|-------|--------|--------------|
| 実機上の Android ヘルパー APK | 開発中（Kotlin ソース＋プロトコル凍結済み） | トポロジ＋予備デバイスの準備後（ゲート 4b） |
| 実機ハードウェア上の iOS リモートトポロジ | スクリプト作成済み、モック合格 | 同上（ゲート 4b） |
| 実機劣化デモ（デュアルスクリーン録画） | デモスクリプトはモックのみ | 同上（ゲート 4b） |
| npm 公開 publish | 未公開 | GC + CEO の承認後 |
| iOS Simulator の実 WDA プロトコルチェーン（ゲート 4a） | CI 内（`.github/workflows/ios-simulator.yml`、手動＋週次）：実 WDA を iPhone Simulator 上でビルド・起動し、`simulator-live.test.ts` がセッション確立 / 自動回復 / ツリー解析 / スクリーンショット / タップ / スワイプをモックなしで実行 | 反映済み |
| Android Emulator プロトコルチェーン＋adb スモーク（ゲート 4a） | CI 内（`.github/workflows/android-emulator.yml`、手動＋週次）：e2e アサーション＋実 Android OS 上での実 adb タップ/スクリーンキャプチャ | 反映済み |

### ゲート 4：2 段階の検証（4a / 4b）

| 段階 | 実行環境 | 証明できること | 証明できないこと |
|---|---|---|---|
| **4a（反映済み）** | GitHub Actions：iPhone Simulator 上の実 WDA（macOS ランナー）；Android Emulator 上の実 adb コマンド | クライアントが話すプロトコル全体（セッション/設定/ツリー/スクリーンショット/タップ/スワイプ/自動回復）が実 WDA と実 Android OS に対して動作すること | 実機のタッチサンプリング、システムダイアログ、通話/ネットワークの中断、無料署名の 7 日期限、ヘルパー APK のバックグラウンド永続性 |
| **4b（ハードウェア待ち）** | Mac Mini ＋予備 iPhone ＋予備 Android、実機 | 4a で証明できないすべて | — |

**言い回し**：「Simulator/Emulator のプロトコルチェーン検証済み」と言い、「実機テスト合格」とは決して言わないこと。

## トラブルシューティング（トップ 10）

| 症状 | 原因 | 修正 |
|---------|-------|-----|
| `npm test` が失敗する | ビルド未完了 | `npm install && npm run build && npm test` |
| WDA の署名が期限切れ | 無料 Apple ID は 7 日間 | `bash scripts/remote-topology/resign.sh`（スマートフォンのロック解除は手動） |
| Hinge の 412 エラー | メール確認チャレンジ | `submitEmailChallenge()` を実行し、メールボックスで完了する |
| セッションの読み込みが拒否される | ファイル権限が緩んだ | `~/.phonehands/hinge.session.json` を削除し、`loginInteractive()` を再実行 |
| OTP プロンプトが実行を拒否する | TTY でないエコーのリスク | パイプ/CI ではなく実際のターミナルで実行 |
| 429 が頻発する | レート制限 | 内蔵バックオフが Retry-After を尊重します；直列キューはスロットル済み（800 ms）；並列化しないこと |
| Android がエージェントに到達できない | relay URL がない/到達不能 | `PHONEHANDS_RELAY_URL` を確認（形式は `packages/android-helper/PROTOCOL.md`） |
| USB でデバイスが認識されない | コンピュータが信頼されていない / usbmuxd が停止 | スマートフォンで「信頼」をタップ；Mac：`brew services start usbmuxd` |
| 書き込みメソッドが使えない | Phase 1 の API エンジンはコンパイル時に読み取り専用 | 仕様です；書き込みはデバイスエンジン経由です（Phase 2 で拡張） |
| どちらのエンジンが動いたか分からない | envelope を読んでいない | すべての結果に `backend` + `degraded` が付きます — そのフィールドを使ってください |

詳細：[docs/troubleshooting.md](./docs/troubleshooting.md)。

## FAQ

**iPhone Use とは何が違うのですか？**
iPhone Use はデバイス層のみ（USB テザリングの WDA）です。PhoneHands はデュアルエンジン（API ＋デバイス）に Router の自動劣化を加え、ワンコマンドのリモートトポロジを備えます。私たちは iPhone Use をクリーンルームで学びました；クレジットは以下に記載しています。

**私のアカウントデータはあなたのサーバーを経由しますか？**
いいえ。セルフホスト、テレメトリゼロで、何も送信されません。

**本番利用できますか？**
いいえ。Phase 1 はモック検証済みで未リリースです。ゲート 4b（実機リテスト）をお待ちください。`examples/dual-demo` はスマートフォンなしでローカル実行できます。

**自分のエージェントへどう接続しますか？**
`@phonehands/core` の統一 Action インターフェース（`read` / `observe` / `tap` …）を直接呼ぶか、「AI アシスタントにインストールさせる」節をあなたのアシスタントに渡してください。現在 MCP サーバーはありません。

**動かない場合は？**
`bash scripts/phonehands-doctor.sh`（読み取り専用；不足しているものと直し方を教えてくれます）を実行し、次に [docs/troubleshooting.md](./docs/troubleshooting.md) を確認してください。

## ドキュメント · サポート · ライセンス

[Getting started](./docs/getting-started.md) · [Architecture](./docs/architecture.md) ·
[Troubleshooting](./docs/troubleshooting.md) · [Quality gates](./docs/quality-gates.md) ·
[Release SOP](./docs/release-sop.md) · [Changelog](./CHANGELOG.md)（現在：v0.1.0、未リリース）·
[Telemetry statement](./ANALYTICS.md)

**依存関係とクレジット**（すべてのアップストリームは [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md) に記載）：

- **appium/WebDriverAgent**（BSD-3）— iPhone 上の UI 自動化サービス
- **juanfont/headscale**（BSD-3）— セルフホストの WireGuard コーディネーション
- **emazaheri/ios-agent**（公開ページ上は MIT、GC 裁定待ち）— デバイスエンジンのアーキテクチャと WDA クライアントの着想
- **agentskills** 標準（Apache-2.0）— スキルの frontmatter 仕様
- クリーンルーム学習：SideTap（ucsandman）の署名運用、iPhone Use、vanxh/instagram-personal-mcp（T2 パターン）

**引用**

```bibtex
@misc{phonehands,
  title = {PhoneHands: two hands for your agent},
  author = {PhoneHands Contributors},
  howpublished = {\url{https://github.com/HUIIIM/phonehands}},
  year = {2026}
}
```

**ライセンス：MIT。** 著作権表示とライセンス表示を保持する限り、商用を含め自由に使用、改変、配布できます。「現状のまま」提供され、保証はありません。サードパーティコンポーネントはそれぞれのライセンスに従います（[THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)）。全文：[LICENSE](LICENSE)。

---
