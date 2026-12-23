<div align="center">

![MacButler バナー](docs/images/banner.png)

# Mac管家 · MacButler

**Hackintosh および純正 Mac（Intel / Apple Silicon）向けの macOS システム管理・ハードウェア制御ツール**

システム監視 · パフォーマンスとファン · AlienFX ライティング · ドライバー更新 · スマートフォン連携

![version](https://img.shields.io/badge/version-2.3.386-green)
![macOS](https://img.shields.io/badge/macOS-13.0+-9cf)
![arch](https://img.shields.io/badge/arch-universal%20x86__64%20%2B%20arm64-blue)
![UI](https://img.shields.io/badge/UI-SwiftUI-orange)
![OpenCore](https://img.shields.io/badge/OpenCore-Hackintosh-777)
![License](https://img.shields.io/badge/license-NO%20CLAUDE%20%C2%B7%20All%20Rights%20Reserved-red)

[简体中文](README.md) · [English](README.en.md) · [繁體中文](README.zh-TW.md) · [한국어](README.ko.md) · [Releases](https://github.com/yimaochem/MacButler/releases) · [Issues](https://github.com/yimaochem/MacButler/issues)

[**⬇️ 最新版 2.3.386 をダウンロード**](https://github.com/yimaochem/MacButler/releases/download/v2.3.386/MacButler-2.3.386.dmg) · [更新情報](https://github.com/yimaochem/MacButler/releases/tag/v2.3.386) · [変更履歴](CHANGELOG.md) · [QQ グループからダウンロード](https://qm.qq.com/q/ruk08zQTZg)

</div>

---

Mac管家（MacButler）は、Hackintosh と純正 Mac（Intel / Apple Silicon）向けの macOS システム管理・ハードウェア制御ツールです。**リアルタイム監視、パフォーマンスモードとファン制御、ライティング、ドライバー更新、ワンクリック診断、EFI バックアップ、スマートフォン連携**を 1 つのネイティブ SwiftUI アプリにまとめています。全 14 ページ、サイドバーの表示項目はカスタマイズ可能です。

ファン、センサー、キーボードバックライト、バッテリー、GPU テレメトリは可能な限り実ハードウェアのチャネルから直接取得します。Alienware 実機での調整から始まり、現在は **24 機種のプロファイル**（Alienware、Lenovo Legion、Dell、HONOR、ASUS TUF、純正 Mac、デスクトップ）に対応。読み取れない項目は「利用不可 / 対象外」と理由を表示し、偽の値で埋めません。他の機種のユーザーは「ワンクリック診断」で診断パッケージを送っていただければ適応拡張に役立ちます。

> **インストールのヒント**：初回起動時に Gatekeeper にブロックされた場合は、`Mac管家.app` を右クリック →「開く」を選択してください。ビルドは開発者による自己署名で、公証は未取得です。

## インターフェース

| システム概要 | パフォーマンスモード | ライティング |
|:---:|:---:|:---:|
| ![システム概要](docs/images/overview.png) | ![パフォーマンスモード](docs/images/performance.png) | ![ライティング](docs/images/lighting.png) |
| マシン全体の状態を一画面で | 5 段階冷却 + スマート自動切替 | AlienFX ゾーン照明とマウス設定 |

> スクリーンショットは Mac管家 2.3.364 の実機画面（ブラック・ブルーテーマ、1180×812）から取得し、加工はしていません。

## 主な機能

- **監視**：システム概要（機種、CPU / GPU、ファン、バッテリー、ディスク、サンプリング状態）、リアルタイム監視（15 分の温度グラフ、ネットワーク速度、プロセスランキング）、ワンクリック診断（読み取り専用チェックと利用不可の理由表示）。
- **調整**：パフォーマンスモード（5 段階冷却、スマート自動切替、手動 / 最大ファン）、ライティング（AlienFX 本体 / キーボード / マウスのゾーン照明、輝度、マウスボタンと DPI）、コントロールパネル（メニューバー表示項目の設定とプレビュー）、ネットワーク修復（Cloudflare 速度測定、診断、項目ごとに戻せる修復）。
- **メンテナンス**：ジャンク削除、アプリ管理（サイズ順表示、アンインストール、更新確認）、ドライバー更新（NullMoth / WhateverXe、AMD ドライバー、NootedRed / NootRX の状態）、バックアップセンター（OC-ESP EFI の読み取り専用バックアップ、フォルダ / APFS コンテナのディスクイメージ化）。
- **システム**：スマートフォン連携（有線 / 無線ミラーリング、PC モード、スクリーンショット、クリップボード）、高度な機能（ディスプレイ、起動、パフォーマンス、入力の修復項目とロールバック案内）、設定（ログイン時に起動、サンプリング間隔、通知しきい値、サイドバー編集、診断パッケージ出力）。

## 対応範囲

| プラットフォーム / 機種 | 利用範囲 | 備考 |
|---|---|---|
| **Intel Hackintosh** | 共通機能 | CPU / メモリ / ディスク / バッテリー / 負荷 / ネットワーク監視とスマートフォン連携。検証済み Alienware では専用機能も利用可能。 |
| **純正 Intel Mac** | 共通機能 + 純正 SMC ファン | 共通機能に加え、純正 SMC 機種では 5 段階とファンごとの手動制御（`FS!` / `F*Tg`）を提供。診断パッケージでの再検証を歓迎します。 |
| **Apple Silicon** | 共通機能 | 共通監視とスマートフォン連携が利用可能。CPU 周波数は非表示。 |
| **Alienware シリーズ** | 共通 + 専用機能 | AlienFX 照明、EC ファンカーブ、dGPU 専用テレメトリ、ドライバー更新を提供。基準機種は Alienware m15 R6。 |
| **その他の機種** | 段階的対応 | ファンチャネルを自動判別（AppleSMC / NCT6686D / NCT6791D / ThinkPad EC / Dell SMM / Dell-Alienware EC / Lenovo Legion EC / Honor EC / ASUS WMI）。未認識機種は安全な読み取り専用のままです。 |

> **データ方針**：GPU 使用率 / VRAM / エンコード・デコードは対応するドライバーチャネルと IOAccelerator の統計に依存します。利用不可の場合は「利用不可 / 読み取りなし」と理由を表示し、偽の数値は表示しません。

## バージョン 2.3.386 の更新内容

- **固定回転数とカスタムカーブの修正**：クイックボタンを静音 / 冷静 / 均衡 / パフォーマンス / フルスピードの 5 段に揃え、本機の範囲にクランプ。固定回転数・カスタムカーブを選んでも編集画面を開くだけで、適用を押すまで書き込みません。カーブはノードのドラッグ、空白クリックでの追加、座標バッジとノード数表示に対応しました。
- **ファン個別手動と読み戻し検証**：実際に 2 系統の PWM を持つ EC 機種にファン個別手動カードを追加。書き込み後に各系統を読み戻して比較し、ミラーリングや拒否があれば失敗としてファームウェアに制御を返します。NCT マルチチャネルは従来の個別カードを維持します。
- **全機種対応の監査**：Dell / Alienware EC、NCT6686D/6687D/6791D、Uniwill、MSI、Legion、ASUS、HONOR、ThinkPad、Dell SMM、標準 AppleSMC（白 Mac / T5810）、読み取り専用 EC を確認。非 PWM バックエンドではファン個別 PWM カードを表示せず、Uniwill の下限を 25% に合わせました。

## インストールと初回起動

1. [Releases](https://github.com/yimaochem/MacButler/releases) から最新の `MacButler-<バージョン>.dmg` をダウンロードし、同じページの `SHA256.txt` で検証できます。
2. DMG を開き、`Mac管家.app` を「アプリケーション」へドラッグします。
3. 初回起動時に Gatekeeper がブロックした場合：App を右クリック →「開く」→ もう一度「開く」。開発者による自己署名で、公証は未取得です。
4. ファン手動制御、ネットワーク切替、ドライバー更新、バックアップのマウントなどは、初回に管理者認証を求められます。マウスボタン割り当てには「アクセシビリティ」権限が必要です。

詳しい操作は [`docs/操作说明书.md`](docs/操作说明书.md)（中国語）／[English](docs/操作说明书.en.md) を参照してください。

## 権限とプライバシー

- **ローカル優先**：監視値、設定、ログ、キャッシュ、診断パッケージはすべて本機に保存され、サーバーへアップロードされません。
- **ネットワーク利用**：更新確認とコミュニティフィードバックの取得（GitHub）、フィードバック送信（確認後に Issues を開く）、帯域幅テスト（Cloudflare）のみ。オフラインでもアプリは動作します。
- **診断パッケージの匿名化**：ホームディレクトリは `~`、シリアル / UUID / MLB は「秘匿」、MAC アドレスは `xx:xx:...` に置換。宛先はデスクトップの zip のみで、自動送信はしません。

## フィードバックと更新

- **GitHub Issues**：<https://github.com/yimaochem/MacButler/issues>
- **QQ グループ**：<https://qm.qq.com/q/ruk08zQTZg>
- **更新**：起動時に GitHub Releases を確認し、新しいバージョンがあれば通知。オフラインや確認失敗でもアプリはロックされません。

## ライセンス · NO CLAUDE

本リポジトリとリリース物は**クローズドソースの専有作品**であり、全権利を保留します。オープンソースではありません。全文は [LICENSE](LICENSE)（[中国語説明](LICENSE.zh-CN.md)）を参照。SPDX：`LicenseRef-MacButler-NoClaude-1.0`。

- **模倣禁止**：作者の事前の書面許可なく、コピー、模倣、改変、リバースエンジニアリング、派生作品の作成、UI / アイコン / 文面 / ドキュメントの模倣、名称変更、ホワイトラベル、再パッケージ、ミラー、レンタル、販売、再許諾、商用利用を禁止します。GitHub Releases、公式 QQ グループなど公式チャネルから入手した未改変パッケージを、自身の端末で個人・非商用に利用すること、公式リリースページのリンクを共有すること、公式チャネル内で未改変 DMG を転送することのみ許可されます。
- **NO CLAUDE**：Anthropic, PBC およびその関連会社・代理人、ならびに Claude、Claude Code、ClaudeBot、Claude-Web、Claude-User、Claude-SearchBot、anthropic-ai などのクローラー、モデル、製品、学習 / 評価パイプラインに対し、本作品へのアクセス、複製、クロール、学習、微調整、蒸留、評価、ベンチマーク、合成データ生成のいかなる権利も付与しません。

## 免責事項

本ツールは Hackintosh および純正 Mac 環境でのハードウェア監視とデバイス連携を目的としています。ファン / EC / ドライバーなど低レベルハードウェアへの書き込みを伴う操作は、必要な権限・影響・ロールバック方法を UI に表示します。お使いのハードウェア環境に応じて利用してください。低レベル操作に起因するシステム上の問題について作者は責任を負いません。
