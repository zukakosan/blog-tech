---
title: "Azure Bastion SSH Vision でコマンドログの記録と AI 解析を試す"
emoji: "🏯"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["azure", "microsoft", "bastion", "ssh"]
published: true
publication_name: "microsoft"
---

:::message
本記事は筆者個人の検証結果に基づくものであり、所属する組織の公式見解を示すものではありません。正確な情報や最新の仕様については、公式ドキュメントをご確認ください。
:::

:::message
2026 年 11 月 26 日時点のプレビュー機能を検証しています。RDP Vision も検証中ですが、AI 解析が完了せず結果を確認できていないため、本記事では SSH Vision を扱います。RDP 側は結果を確認できれば後日追記します。
:::

# はじめに

以前、Azure Bastion のセッション録画機能を使って、VM 上での作業内容をストレージ アカウントに保存する方法を紹介しました。

https://zenn.dev/microsoft/articles/20240611-bastion-session-rec

ただ、録画やログから気になる操作を探すのは手間がかかります。

今回試す **SSH Vision** は、SSH のコマンドログを AI で解析し、潜在的にリスクのある操作を提示してくれる機能です。

https://learn.microsoft.com/ja-jp/azure/bastion/rdp-ssh-vision

Linux VM に接続し、記録されるファイルと AI の指摘内容、解析までの時間を確認します。

# SSH Vision とは

SSH Vision は、**セッション終了後にコマンドログを解析**し、セッション概要、全体リスク、個別コマンドのカテゴリ・重大度・信頼度を返します。画面録画を解析する RDP Vision とは入力データが異なります。

解析はセッション終了後で、完了までの時間も変動するため、**即時判断が必要なリアルタイムのアラート用途ではなく、事後調査を支援する機能**と考えるのがよさそうです。操作をブロックするものではなく、指摘されたコマンドは元ログの出力や前後の操作と照合します。

# 検証環境

今回は、以下の構成で検証しました。

| 項目 | 構成 |
| --- | --- |
| リージョン | East Asia |
| Azure Bastion | Premium SKU |
| Linux VM | Ubuntu 24.04 |
| 接続方法 | Azure portal からのブラウザー接続 |
| 保存先 | ストレージ アカウントの `recordings` コンテナー |
| Bastion からの書き込み認証 | システム割り当てマネージド ID |

VM にパブリック IP は付与せず、Bastion 経由で接続します。保存先は匿名 Blob アクセスを禁止し、Private Endpoint は構成していません。

:::message
プレビュー中は、通常の Azure portal ではなく https://preview.portal.azure.com を使用します。Premium SKU と対応リージョンが必要です。また、ネイティブクライアントから接続したセッションは、録画・コマンドログ・Vision の解析対象になりません。
:::

# SSH Vision の有効化

## セッション録画の保存先を構成する

ストレージ アカウントとコンテナーを用意し、Bastion のマネージド ID に書き込み権限、閲覧ユーザーに読み取り権限を設定します。必要なロールと保存先の構成は、次のドキュメントにしたがいます。

https://learn.microsoft.com/en-us/azure/bastion/session-recording

また、ブラウザーで録画を閲覧するため、Blob サービスの CORS を次のように設定します。

| 項目 | 設定値 |
| --- | --- |
| Allowed origins | `https://` に Bastion の完全な DNS 名を続けた値 |
| Allowed methods | `GET` |
| Allowed headers | `*` |
| Exposed headers | `*` |
| Max age | `86400` |

Allowed origins は利用する Bastion の DNS 名に絞ります。

## 構成画面で Vision を有効にする

プレビューポータルで Bastion の [設定] → [構成] を開きます。画面には RDP Auditing / SSH Auditing の 2 つのグループがあり、それぞれのチェックボックスは次の役割になっています。

| グループ | チェックボックス | 有効にすると何が行われるか |
| --- | --- | --- |
| RDP Auditing | Session Recording | RDP / SSH の画面録画を保存する。SSH Auditing 側の同名項目と共通の設定 |
| RDP Auditing | RDP Vision (Preview) | RDP の画面録画を AI で解析する。Session Recording が必要 |
| SSH Auditing | Session Recording | 上記と同じ録画設定。SSH だけを録画するための独立した設定ではない |
| SSH Auditing | Command Logging (Preview) | SSH のコマンドログを保存する。このチェックだけでは AI 解析は有効にならない |
| SSH Auditing | SSH Vision (Preview) | SSH のコマンドログを AI で解析する。Command Logging が必要 |

**画面録画は RDP / SSH 共通ですが、コマンドログの記録と AI 解析は別設定**です。SSH Vision には [Command Logging (Preview)] と [SSH Vision (Preview)] を有効にします。今回は画面録画も有効にしました。画像では、並行して検証している RDP Vision も有効になっています。

![RDP Vision と SSH Vision を有効にした Bastion の構成画面](/images/20261126-rdp-ssh-vision/vision-configuration.png)

設定を適用し、更新が完了してから VM に接続します。

:::message
**Vision を有効にする前に記録されたセッションは、あとから解析されません。** 設定変更後に、新しいセッションで操作する必要があります。
:::

# Linux VM 上で操作してみる

検証専用 VM で、通常の確認コマンドに加えて以下の操作を試しました。実際の認証情報や業務データは使用していません。

- `sudo whoami` による実効ユーザーの確認。
- `VISION_TEST_NOT_A_REAL_SECRET` というダミー文字列の保存・表示・削除。
- テスト用ファイルの権限を `600` → `666` → `600` に変更し、`ls -l` で確認。

ファイル権限の数字は、左から「所有者・グループ・その他」の権限を表します。`6` は読み取り＋書き込み、`0` は権限なしです。

| 設定 | `ls -l` の権限表示 | 意味 |
| --- | --- | --- |
| `600` | `-rw-------` | 所有者だけが読み書きできる |
| `666` | `-rw-rw-rw-` | 所有者・グループ・その他のすべてに読み書きを許可する |
| `600` に戻す | `-rw-------` | グループ・その他への許可を取り消す |

いずれも実行権限は付けていません。このように権限を広げて元に戻す操作と、正規の sudo 操作がどう評価されるかを確認します。権限変更は検証専用ファイルだけで行います。

# どのようなファイルが保存されるのか

セッションを切断したあと、保存先のコンテナーを開くと、録画やコマンドログのファイルが確認できました。

![セッション録画と SSH コマンドログが保存された Blob 一覧](/images/20261126-rdp-ssh-vision/recording-blobs.png)

今回、SSH セッションで確認できたファイルは、次のとおりです。

| 接続 | 拡張子 | 今回確認した内容 |
| --- | --- | --- |
| SSH | `.guac` | SSH セッションのグラフィカルな録画 |
| SSH | `.log` | 入力コマンドや端末の出力を含むテキスト |
| SSH | `.log.timing` | ログと同じ名前で生成されたタイミング用ファイル。内部仕様は未確認 |
| SSH | `.log.json` | SSH Vision の AI 解析結果 |

ファイル名には VM 名、プロトコル、接続ユーザー、セッションの ID が含まれていました。同じ SSH セッションのファイルは、拡張子より前の名前が共通になっているため、対応付けできます。

なお、`.guac` は MP4 のような一般的な動画ファイルではありません。公式の閲覧方法は Bastion の [セッション録画] にある [View recording] からプレーヤーを開く方法です。今回の録画を一般的な動画プレーヤーで再生できるかまでは確認していません。

## SSH ログには出力も含まれる

SSH の `.log` を確認すると、実行したコマンドだけでなく、その出力や端末の制御文字も含まれていました。

たとえば、`sudo whoami` に対して `root` が返ったことや、`ls -l` でファイルの権限が `600` → `666` → `600` と変わったことを確認できます。ダミー文字列の表示と、その後の削除も記録されていました。

**コマンドだけでなく、その出力と前後の操作も確認できます。** ただし、画面に出ない処理やスクリプト内部、終了コードまで記録されるかは未確認です。

# SSH Vision の解析結果

## 結果を表示する場所

AI の解析結果は、Bastion の [設定] → [セッション録画] から確認します。対象セッションの [View AI analysis] を開くと、全体リスクやセッション概要、リスク候補となったコマンドを確認できます。

SSH 側では AI Analytics の表示を確認でき、ストレージにも `.log.json` が生成されていました。

![SSH Vision が sudo whoami を権限昇格として指摘し、重大度と信頼度を High と評価した解析結果](/images/20261126-rdp-ssh-vision/ssh-ai-analysis.png)

## sudo whoami が High と評価された

今回取得した JSON では、セッション全体のリスクが `high`、個別イベントが 1 件になっていました。指摘されたコマンドは `sudo whoami` です。

以下は、取得した JSON から、判定に関係する項目を抜粋したものです。

```json
{
  "schemaVersion": "1.0",
  "analysisType": "sshLog",
  "overallRisk": "high",
  "events": [
    {
      "description": "User executed sudo to escalate privileges and confirmed root access.",
      "command": "sudo whoami",
      "risk": {
        "category": "privilegeEscalation",
        "severity": "high",
        "confidence": "high",
        "reason": "The command explicitly uses sudo to gain root privileges, which is a high-risk action even if used for legitimate testing, as it can be abused for unauthorized access."
      }
    }
  ]
}
```

理由は、正規のテストであっても sudo による権限利用は悪用される可能性がある、という内容です。今回は許可された操作なので、不正と断定されたのではなく、**権限を使った操作が確認候補として提示された**と考えるのがよさそうです。

また、元ログの `root` という出力から、root の権限でコマンドが実行されたことは確認できますが、対話シェル全体が root に切り替わったという意味ではありません。AI の説明も、実際に行った操作と照合して読む必要があります。

## 権限変更は要約に含まれるが、個別イベントにはない

セッション概要では、sudo による権限利用と、テストファイルの権限を試したことに触れていました。また、データの持ち出しやバックドアのインストールは観測されなかった、という説明でした。

一方、個別イベントとして返されたのは `sudo whoami` の 1 件だけです。ファイルの権限変更やダミー文字列の保存は、独立したイベントとしては返っていませんでした。

**ログの操作件数と、AI がリスク候補として提示する件数は別**です。また、「観測されなかった」という要約も、不正操作がないことの保証ではありません。

## 解析結果が生成されるまでの時間

今回の SSH セッションは約 46 秒でした。2026 年 11 月 26 日の JST で、録画の最終更新が 17:22:17、解析結果の `.log.json` の生成が 17:23:04 となっており、最終更新から約 47 秒で JSON が生成されていました。

これは Blob の時刻差であり、ポータルで結果が見えるまでの時間を厳密に計測したものではありません。公式ドキュメントでも解析所要時間は変動するとされているため、毎回この時間で完了するとは限りません。

# 録画一覧で発生した権限エラー

一覧取得時に遭遇したエラーと対処も記載しておきます。

## Shared Key を禁止した場合

`KeyBasedAuthenticationNotPermitted` が発生しました。Bastion の書き込みはマネージド ID でも、失敗したポータル側の要求はキー認証でした。

今回は検証用ストレージの Shared Key アクセスを許可して解消しました。匿名アクセス禁止・HTTPS・TLS 1.2 は維持しています。本番では安易に制限を緩めず、要求の認証方式と組織の要件を確認してください。

## Blob インデックスタグの読み取り権限

`AuthorizationPermissionMismatch` は、`include=metadata,tags` を含む Blob 一覧取得で発生しました。閲覧ユーザーの `Storage Blob Data Reader` では、Blob インデックスタグの読み取り権限が不足していました。`include=tags` の追加権限については、次のドキュメントに記載されています。

https://learn.microsoft.com/en-us/rest/api/storageservices/list-blobs#permissions

今回は、次の DataAction だけを持つカスタムロールを追加し、閲覧ユーザーに `recordings` コンテナーのスコープで割り当てました。

```text
Microsoft.Storage/storageAccounts/blobServices/containers/blobs/tags/read
```

既存の `Storage Blob Data Reader` は残し、書き込み・削除権限を追加せずに一覧表示を確認できました。

# おわりに

SSH Vision では、コマンドと出力がログに残り、AI の解析結果も JSON として保存されることを確認できました。正規の `sudo whoami` も High と評価されるため、指摘は不正の断定ではなく、調査の入り口として使うのがよさそうです。

ログをすべて読み返す前に確認候補を絞れるのは便利ですが、最終的な判断には元ログとの照合が必要です。記録には機微な情報も含まれ得るため、閲覧権限や保持期限にも注意してください。

なお、確認時点ではプレビュー中の Vision 自体の課金は無効とされていますが、Bastion Premium やストレージなどの通常料金は発生します。検証後は不要なリソースを削除しておきましょう。
