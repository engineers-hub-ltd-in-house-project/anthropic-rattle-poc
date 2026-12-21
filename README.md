# anthropic-rattle-poc

Anthropic が研究プレビューとして公開した言語 [Rattle](https://github.com/anthropics/rattle) を試す PoC です。入出金の計算に契約を付けて証明し、その計算を使う小さな HTTP サーバーを動かします。

## 結果（2026-12-21）

- `bazel build //wallet` が成功し、2 つの関数の契約がすべての入力で守られることを証明しました（411 秒。標準ライブラリの検査を含む）。
- `withdraw` の `Some(balance - amount)` をわざと `Some(balance)` に書き換えると、証明が 2 秒で止まりました。AnTT は反例として「残高 1、出金額 1 で `Some 1` を返す」を示しました。
- `bazel build //server` が成功し、検証済みの実行ファイル（278,088 バイト、静的リンク）ができました。他言語の関数を呼ばないので、仮定として扱う契約（`server.verdict.axioms`）はありません。
- curl で試した結果は次のとおりです。

| リクエスト | 応答 |
|---|---|
| `GET /` | 200 `{"balance":0,"message":"ok"}` |
| `GET /deposit?amount=100` | 200 `{"balance":100,"message":"deposited 100"}` |
| `GET /withdraw?amount=30` | 200 `{"balance":70,"message":"withdrew 30"}` |
| `GET /withdraw?amount=1000` | 409 `{"balance":70,"message":"refused: insufficient balance"}` |
| `GET /deposit?amount=18446744073709551615` | 409 `{"balance":70,"message":"refused: the balance would overflow"}` |
| `GET /deposit?amount=abc` | 400 `{"balance":70,"message":"amount must be a whole number"}` |
| `GET /nowhere` | 404 `{"balance":70,"message":"not found"}` |

Rattle の脅威モデルによると、検証済みの実行ファイルは、信頼する部分が正しいという前提で、どの入力でも未定義動作を起こしません。HTTP の応答の中身や、ネットワークの入出力の動きは証明の対象外です。

## 構成

| パス | 内容 |
|---|---|
| `wallet/` | 入出金の計算のライブラリ。Rattle の契約を付けたクレート |
| `server/` | `wallet` を使う HTTP サーバー。Rust の書き方（`#![dialect(Rust)]`）で書いたクレート |
| `MODULE.bazel` | Rattle のリポジトリを `local_path_override` で参照する Bazel のモジュール |

### wallet: 証明する性質

| 関数 | 契約 |
|---|---|
| `deposit(balance, amount)` | `Some(b)` を返したら `b` は `balance + amount` に等しい。`None` を返すのは、和が `u64` に収まらないときだけ |
| `withdraw(balance, amount)` | `Some(b)` を返したら `b + amount` は `balance` に等しい。`None` を返すのは、`balance` が `amount` より小さいときだけ |

どちらも `#[total]` で、すべての入力で必ず終わることも証明の対象です。契約は `ensures` の節に書き、AnTT が証明を確かめます。

### server: API

`127.0.0.1:8787` で待ち受け、応答は JSON で返します。

| リクエスト | 動作 |
|---|---|
| `GET /` | 現在の残高を返す |
| `GET /deposit?amount=N` | `wallet::deposit` で入金する。和が `u64` に収まらなければ 409 を返す |
| `GET /withdraw?amount=N` | `wallet::withdraw` で出金する。残高が足りなければ 409 を返す |

`#![dialect(Rust)]` のクレートは、契約を書かなくてもメモリの安全をコンパイラが証明します。ネットワークの入出力の動きは証明の対象外です。

## 必要なもの

- x86-64 の Linux（AVX2）、gcc、Bazelisk（`bazel` として）
- ビルド済みの Rattle のコンパイラ。この PoC は、隣のフォルダ `../anthropics-rattle/rattle` に [anthropics/rattle](https://github.com/anthropics/rattle) を置き、README の手順で `build/rattle` まで作ってある前提です。ソースからのビルドには 32 GiB のメモリと数時間が要ります。

## 使い方

```sh
# wallet の証明を確かめる
bazel build //wallet

# サーバーをビルドして起動する
bazel run //server

# 別の端末から試す
curl 'http://127.0.0.1:8787/deposit?amount=100'
curl 'http://127.0.0.1:8787/withdraw?amount=30'
curl 'http://127.0.0.1:8787/withdraw?amount=1000'   # 残高が足りないので 409
```

## 注意

Rattle は研究プレビューで、保守されず、本番での利用は想定されていません。この PoC も検証用で、本番には使わないでください。
