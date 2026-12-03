# zaxel-sns

ZAXEL の SNS 投稿（X / Threads / Instagram / YouTube / はてな / note）の本文・素材・週次レポートの置き場。
Buffer が画像・動画を URL から取得するため、公開リポジトリにしている。

- `posts/YYYY-MM/ZX-SNS-<ID>/post.md` … 媒体ごとの本文（`### X` などの見出しで分ける）
- `posts/YYYY-MM/ZX-SNS-<ID>/assets/` … 画像・動画（動画は1ファイル100MBまで。mp4 は Git LFS）
- `reports/YYYY-MM-DD.md` … 週次レポート

管理表は Notion「ZAXEL SNS投稿企画」。運用の手順（スキル）は zaxel リポジトリの `.claude/skills/sns-*`。

## 置かないもの
公開リポジトリなので、顧客名・個人名・社外秘の数字・未公開の製品情報は置かない。
