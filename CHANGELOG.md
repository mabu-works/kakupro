# 📜 更新履歴

更新履歴はこのファイルに記録します。

## v1.0.0（2026-11-28）

### 追加

- コアロジック（データプール・生成・状態操作・整形）の単体テスト 15 件（`tests/`、node:test、依存なし）
- CI に手動実行（workflow_dispatch）と単体テストのステップを追加
- Issue / PR テンプレートと CONTRIBUTING.md（統一開発フロー）を追加

### 変更

- 全リポジトリ作り直しの一環として、同一仕様のままゼロから再実装。バージョンを 1.0.0 にリセット（旧 Web 版は日付管理）
- 純粋ロジックを `js/profile-core.js` に分離（挙動は同一）
- Service Worker のキャッシュ名を `kakupro-v1` にリセット（旧コードは `kakupro-v3`）
- Windows 版 exe は GitHub Release への添付をやめ、`windows/build.bat` / `build.sh` での各自ビルドに一本化
