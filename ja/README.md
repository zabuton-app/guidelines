# 座布団シリーズ ガイドライン

座布団（zabuton）ブランドの全アプリで、ブランド表現・画面 UI・リリース運用を統一するためのルール集。新しいアプリを作るとき、既存アプリを変更するときは、必ずこのガイドラインに従うこと。

[英語版](../README.md)を正とする。このディレクトリはその日本語訳で、内容が食い違う場合は英語版に従う。

## 適用範囲

- [巡（meguri）](https://github.com/zabuton-app/meguri) — ローカルメディアブラウザ。本ガイドラインのリファレンス実装
- [刻（kizami）](https://github.com/zabuton-app/kizami) — トレイ常駐ポモドーロタイマー
- 今後追加される座布団シリーズの全アプリ

## 章立て

- [00 ブランドと命名](00-brand.md) — シリーズ名・アプリ命名規則・表示名の規約
- [01 レイアウト](01-layout.md) — アプリシェル（左レール + コンテンツ）・ロゴの表示位置・トレイアイコン
- [02 ナビゲーション](02-navigation.md) — ルーティングとルーテッドモーダルの規約
- [03 設定画面](03-settings.md) — 設定モーダルの寸法・セクション構成・行パターン
- [04 テーマ](04-theme.md) — Base16 カラーシステム、対応必須テーマ、CSS テーマ
- [05 コンポーネント](05-components.md) — 共有 UI コンポーネントとレールボタン仕様
- [06 About とライセンス](06-about-and-licensing.md) — About セクションの必須項目
- [07 i18n](07-i18n.md) — 翻訳キーの命名規約と Provider の API 形
- [08 ロゴ](08-logo.md) — 漢字 1 文字ロゴの構成・カラー・書き出しサイズ
- [09 リリースと更新確認](09-release-and-update.md) — バージョニング・配布・アプリ内更新通知
- [10 記述言語](10-language.md) — リポジトリ成果物は英語・日本語で書く例外の一覧
- [11 E2Eテスト](11-e2e-testing.md) — E2EはXvfb上でX11に固定して実行する
- [12 マスコット](12-mascot.md) — 公式キャラクターの位置づけ・アセットの置き場所・背景による使い分け
- [13 ネットワーク機能](13-network.md) — 外部への通信と、他の端末からの接続を受け付ける機能の決まり

## 基本原則

- **技術スタックの統一**: Electron + React 19 + TypeScript + Tailwind CSS v4 + shadcn/ui（Radix）+ lucide-react + TanStack Query
  - TanStack Query はサーバ状態やキャッシュ・無効化を要する非同期リードを持つアプリに限る。それらが無いアプリは導入しなくてよい
- **リポジトリの記述言語は英語**: コード・ドキュメント・コミット・Issue/PR は英語で書く。例外は [10 記述言語](10-language.md) を参照
- **リファレンスは巡**: 迷ったら巡の実装を正とする。共有コードはコピー運用（パッケージ化はしない）とし、コピー後に独自の差分を作らない
- **ファイル構成を揃える**: `src/components/<App>Rail.tsx`、`src/routes/Settings/{index,SettingsModal,AboutSection}.tsx`、`src/themes/{base16,schemes,ThemeProvider}.ts(x)` のように、同じ役割のファイルは同じ場所・同じ名前に置く
