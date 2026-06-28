# escape the backrooms on wasm

完全サーバーレス（維持費￥0）で、PCクライアント側およびスマホ側を完全無改造（バニラ互換）のまま、スマホブラウザから『Escape the Backrooms』のPC版マルチプレイへクロスプレイ乱入するためのWebOSゲームコンテナ基盤。

## 🏛️ コアアーキテクチャ

### 1. クライアントサイド（スマホブラウザ / PWA）
- **CPU翻訳:** Box64 / FEX-Emu の `Wasm64` 移植版。UE5への `-onethread` 起動引数インジェクション。
- **グラフィックス:** DirectX 11 ➔ 精選版DXVK ➔ WebGPU パイプライン。
- **軽量・高画質化:** 540p〜720pの極小負荷レンダリング ＋ `WebNN API` によるハードウェア加速AI超解像。
- **シェーダー最適化:** 事前WGSLコンパイル ＋ 起動時プレウォーミング。
- **オーディオ:** 音響処理をスキップし、生の音声データを `Web Audio API` へ直結。
- **VFS (ファイルI/O):** `vfs-http-fuse` による HTTP Range Requests オンデマンドアセット取得（投機的プリフェッチ実装）。

### 2. エッジサイド（Cloudflare Workers）
- **通信プロトコル:** `WebSocket over HTTP/3 (RFC 9220)` による超低遅延トンネリング（維持費￥0）。
- **認証:** `steam-user` を経由した正規 Valve CM 認証。本物のゲームセッション用 AppTicket のインジェクション。
- **パケットルーティング:** Workers内の `GameNetworkingSockets (Wasm)` でSDRカプセル化し、「Valve公式SDR WebSocketリレー」を経由してバニラPCホストへ射出。
- **同期補正:** クライアントサイド先読み（Client-side Prediction） ＋ 線形補間（Linear Interpolation）。

## 🛠️ 開発ロードマップ（予定）
- [ ] Phase 1: Cloudflare Workers ➔ Valve公式SDR ➔ PCホスト間のパケット開通（認証と通信の突破）
- [ ] Phase 2: 精選版DXVK ＋ WebGPUによる超軽量3D描画テスト
- [ ] Phase 3: VFS（オンデマンド範囲読み込み）のUE5ダミーpakテスト
- [ ] Phase 4: 全レイヤーの統合
