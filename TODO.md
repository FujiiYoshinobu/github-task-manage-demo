# TODO — task-demo

最軽量のタスク管理。GitHubのIssue/Projectを使わず、このファイルだけで回す方式。
Claude が Edit で直接チェックを付け外しできる。詳細な議論が要るものだけ Issue を立てる。

## v0.1 MVP
- [x] 共通レイアウト (Header/Footer) を作成
- [x] /login ページを作成
- [ ] /api/auth 認証APIルートを作成  ← doing
- [ ] /dashboard ページを作成
- [ ] バグ: ログイン後のリダイレクトが効かない

## v0.2 polish
- [ ] /settings ページを作成
- [ ] 改善: ページ遷移時のローディング表示
- [ ] README整備とVercelデプロイ設定

## 運用メモ
- `[ ]` 未着手 / `[x]` 完了。着手中は末尾に `← doing` を付ける。
- 優先度は上から順（並び順＝優先度）。
- コードに直結する変更は PR 本文に該当行を書いてレビューする。
