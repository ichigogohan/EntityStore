# EntityStore 開発ガイド

## セットアップ

Node.js 22 系と Docker Compose v2 を使う。npm プロジェクトは独立しており、初回は作業対象のディレクトリでそれぞれ `npm ci` を実行する。

## 変更箇所ごとの検証

| ディレクトリ | 役割 | 確認手順 |
| --- | --- | --- |
| `packages/entity-store` | TypeScript クライアント | `npm run build`。公開 API の変更時は続けて Playground もビルドする。 |
| `playground` | Vite デモ UI | ライブラリの `dist/index.js` を読み込むため、先に `packages/entity-store` でビルドし、次にここで `npm run build` を実行する。 |
| `services/profile-server` | Fastify API | Prisma Client を生成し、`npm run typecheck` と `npm test` を実行する。実 DB を使う結合テストは [テスト一覧と実行例](services/profile-server/tests/README.md) を参照。 |

## ローカル起動

- ルートの `.env.example` を初回のみ `.env` にコピーし、DB の認証情報を設定する。ルートで `docker compose config --quiet` を実行する。`migrate` と `profile` は同じイメージを使うため、`docker compose build profile` で一度ビルドしてから `docker compose up --no-build -d` で起動する。標準設定では `http://localhost:3000/health` で DB と Redis の接続状態を確認できる。
- Playground は `playground/.env.local` の `VITE_API_URL` を API の URL に設定し、`playground` で `npm run dev` を実行する。アイコンをアップロードする場合は別途、画像サーバーの URL を `VITE_IMG_API_URL` に設定する。
- Prisma や Compose の変更時は [Compose CI](.github/workflows/compose-database.yml) の新規 DB 起動、再起動後のデータ保持、マイグレーション失敗時の起動制御を確認する。ボリュームを削除する検証は使い捨ての環境で行う。既存 DB の更新手順は [README](README.md) を参照。
