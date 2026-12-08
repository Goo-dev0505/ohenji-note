# おへんじ帖

自分のnote記事についたコメントをまとめて確認し、返信が必要なコメントを探すためのPWAです。コメントを選ぶとnoteの該当ページが開き、返信はnote上で行います。

## はじめて使うとき

1. 設定にnoteのURL名（`note.com/` に続くユーザー名）を入力します。
2. 一覧を更新し、未返信などの状態を確認します。対象を絞りたいときは、設定で取得する期間を変更できます。
3. 返信したいコメントを開き、note本体から返信します。

URL名、表示期間、手動で付けた返信済みの印、対応対象のコメントのキャッシュはブラウザに保存されます。コメントや公開記事の取得にはCloudflare Workersのプロキシを使います。

## 開発

Node.js 22（22.12以降）で、リポジトリのルートから実行します。

```bash
npm ci
npm run dev
```

Viteが表示するURLを開きます。本番用のパスは `/ohenji-note/` です。

| コマンド | 内容 |
|---|---|
| `npm test` | Vitestでテストする |
| `npm run build` | `dist/` にフロントエンドとService Workerを出力する |
| `npm run preview` | ビルド結果をローカルで確認する |

## 構成

- [`src/`](src/) に画面、noteデータの取得、ブラウザ内の保存処理があります。
- [`worker/`](worker/) にCloudflare Workersの実装と設定があります。
- [GitHub Actionsのデプロイ設定](.github/workflows/deploy.yml) がフロントエンドをGitHub Pagesに配信するための設定です。
- [処理シーケンス図](docs/sequence.md) に、一覧取得とnoteへの遷移の流れをまとめています。
