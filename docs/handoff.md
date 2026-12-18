# 引き継ぎ

- 現状: https://man-hour-cf.kusanaginoturugi.workers.dev で稼働中。Cloudflare Access (チーム showway) で保護済み
  - Access の AUD は workers.dev の Access 有効化で自動作成されたアプリのもの
  - Login method はまだ authentik に絞っていない
- 認証は `CLOUDFLARE_API_TOKEN` 環境変数 (wrangler login は不要)
- デプロイ: `master` に push すると Workers Builds (Git 連携) が自動でデプロイする。手で `wrangler deploy` すると二重になるので、push 後は GitHub のチェック「Workers Builds: man-hour-cf」と `npx wrangler deployments list` で確認する
- 次にやること: `docs/plan.md` の残タスク
- 注意
  - `DEV_USER_EMAIL` は localhost からのアクセスでしか効かないが、本番の vars/secret には入れないこと
  - `ACCESS_*` 未設定だと全部 401 (fail closed)
  - `worker-configuration.d.ts` は `npm run typecheck` で生成する (git 管理外)
  - npm の install scripts は `package.json` の `allowScripts` で esbuild / workerd だけ許可している。版ごとの許可なので、wrangler を上げて workerd / esbuild の版が変わったら `npm install-scripts ls` で確認し、`npm install-scripts approve <pkg>@<版>` で入れ替える
  - `src/lib.ts` で `Env` を `declare global` で拡張しない。`wrangler types` が手元の `.dev.vars` から必須の型を出してぶつかる。Access / 開発用の値は `authenticate()` の `AuthVars` で読む
  - `wrangler.jsonc` に `database_id` を入れたのでローカル D1 は別ファイルになった。ローカルで `no such table` が出たら `npm run db:migrate:local`
