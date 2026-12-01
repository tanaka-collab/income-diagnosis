# AI開発の受け渡しルール（追加料金なし運用）

このリポジトリの開発用連絡帳はGitHubに一元化します。Codexの実行には **ChatGPT PlusでログインしたCodex Cloud** を使用します。OpenAI APIや課金付きGitHub ActionsによるCodex起動は使用しません。

## 役割
- 責任者: 目的・優先順位・重要な変更や本番反映の最終承認
- ChatGPT: 指示の整理、GitHub上のファイル更新、Codexの報告・PR確認
- Codex: 明示的に起動された作業の実装・テスト、GitHubへの作業報告

## 共通ファイル
- `HANDOFF_TASK.md`: 指示、作業範囲、受け入れ基準、タスク状態
- `CODEX_LATEST.md`: Codexが実際に行った作業・テストの結果
- `PROJECT_STATUS.md`: 全体の状況・未解決事項・関連PR

## 普段の使い方
1. 責任者はChatGPTに開発の目的を伝える。
2. ChatGPTは `HANDOFF_TASK.md` に指示を記録する（ユーザーの依頼に基づくこと）。
3. 責任者はCodex Cloudでこのリポジトリを選び、作業を起動する。必要に応じて「`AGENTS.md` と `HANDOFF_TASK.md` を読んで実行」と短く伝える。
4. Codexは作業ブランチ上で変更とローカル検証を行い、`CODEX_LATEST.md` に事実ベースの報告を記録し、GitHubにコミット・プッシュまたはDraft PRを作成する。
5. 責任者がChatGPTに進捗を尋ねたとき、ChatGPTはGitHub上の最新版とPRを読み、結果を確認する。

## 安全条件と限界
- 手動でCodex Cloudを起動する必要がある。GitHubのファイル更新だけではCodexは自動起動しない。
- Codexの完了がこのChatGPTチャットに自動で通知されるわけではない。
- `main` への直接変更、PRマージ、本番デプロイ、課金、外部送信は責任者の明示的承認なしに行わない。
- このリポジトリはpublic。APIキー、個人情報、求職者情報、機密ログをファイルやPRに残さない。
- コード変更は通常、別ブランチのDraft PRにまとめる。未実施のテストを成功と書かない。
- 履歴書き換え・既存作業の破棄、無制限の再試行をしない。
- APIキーはこの運用のためには作成・登録しない。

## Mandatory storage priority (all AI agents)
- Use authorized GitHub writes and storage as the authoritative record whenever suitable; prioritize GitHub over persistent local copies. Never upload secrets, personal data, restricted material, or unauthorized content.
- On the user's Windows device, D: is only for necessary local execution, temporary work, or material that cannot be stored on GitHub. Use the approved D: workspace and avoid duplicate persistent copies.
- New agent-controlled writes to the user's C: drive, including fallback, recovery, caches and checkpoints, are prohibited. Stop the affected operation if compliance is impossible; do not assume exceptions. Separate explicit user authorization is required for any exception. Cloud workspace storage is not the user's C: drive.
- Propagate this rule to ChatGPT, Work, Codex Local/Cloud, goals, automation and delegated instructions. Check resolved destinations and storage priority before writing; report verification and limitations. Preserve existing approval, privacy, security, branch and deployment restrictions.
