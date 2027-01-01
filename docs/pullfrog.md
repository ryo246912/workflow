# Pullfrog のモデルと再試行

`.github/workflows/pullfrog.yml` は、最初の agent が失敗した場合に OpenCode の無料モデルで一度だけ再試行する。再試行では `PULLFROG_MODEL` を指定し、Pullfrog Router の課金経路を使わない。

## アカウント設定

OpenCode の `Models only` 権限の API キーを、Pullfrog のアカウント共通の Providers → OpenCode に登録する。リポジトリの GitHub Actions secret `OPENCODE_API_KEY` も利用できる。

- OpenCode の無料モデルだけを使う場合は、BYOK と無料モデルを選択する。
- Pullfrog Router の付与クレジットも使う場合は、OpenCode の接続を確認した後、Providers を Pullfrog Router、既定モデルを Efficient / DeepSeek Flash に設定する。リポジトリのモデル上書きがある場合は解除する。
- 無料運用では支払い方法を追加せず、自動チャージを無効にし、残高を購入しない。OpenCode 側も有料プラン・残高購入・自動チャージを使わない。

Router 利用時は、最初の実行が console のモデルと残高を使う。残高不足で agent が失敗すると、再試行が OpenCode の無料モデルを使う。無料モデルにも利用上限があり、再試行も失敗した場合は workflow が失敗する。有料モデルへの再試行は行わない。

Pullfrog Router の残高はプリペイド残高であり、毎月補充される無料枠とは扱わない。付与クレジットがなければ Router は利用できない。

## 再試行の範囲

- Action はエラー種別を output に公開していないため、残高不足以外の agent 失敗も再試行する。途中まで行ったレビューや変更がある場合、再試行によって処理が重複する可能性がある。
- 会話途中からのモデル切り替えではなく、同じ依頼を最初から実行し直す。
- job のタイムアウトやキャンセル、checkout の失敗など、agent の失敗結果が得られない場合は再試行しない。
- Pullfrog サーバー側で workflow の起動自体を拒否された場合、この再試行は実行できない。
- この再利用可能 workflow を呼び出すリポジトリに適用される。呼び出し側は変更を含む ref を指定し、`id-token: write` と `contents: read` を許可する。GitHub Actions secret を使う場合は `OPENCODE_API_KEY` を渡す。
- GitHub Actions の実行時間・保存容量の料金はモデル料金とは別。

## 確認する内容

API キー登録後、実際の run で最初のモデル・課金経路と、retry の `PULLFROG_MODEL` による上書きを確認する。Router の残高不足から retry が成功することを確認するまでは、全リポジトリの移行完了とは扱わない。

参照: [Router の残高と自動チャージ](https://pullfrog.com/docs/router)、[モデルの優先順位](https://pullfrog.com/docs/models#model-resolution)。
