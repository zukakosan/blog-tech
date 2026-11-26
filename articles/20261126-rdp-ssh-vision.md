---
title: "Azure Bastion RDP Vision / SSH Vision で作業内容を記録して AI による解析を試す"
emoji: "🏯"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["azure", "microsoft", "bastion", "rdp", "ssh"]
published: false
publication_name: "microsoft"
---

:::message
本記事は筆者個人の検証結果に基づくものであり、所属する組織の公式見解を示すものではありません。正確な情報や最新の仕様については、公式ドキュメントをご確認ください。
:::

:::message
2026 年 11 月 26 日時点のプレビュー機能を検証しています。Windows の RDP Vision も試しましたが、AI 解析がなかなか完了しなかったため、本記事では SSH Vision の検証結果を中心に紹介します。RDP 側は、解析結果を確認できれば後日追記します。
:::

# はじめに

以前、Azure Bastion のセッション録画機能を使って、VM 上での作業内容をストレージ アカウントに保存する方法を紹介しました。

https://zenn.dev/microsoft/articles/20240611-bastion-session-rec

録画しておけば、あとから作業内容を確認できます。ただ、長い録画を最初から見返したり、SSH のログから気になる操作を探したりするのは、なかなか手間がかかります。

今回、Azure Bastion に **RDP Vision / SSH Vision** という機能がプレビューで公開されました。RDP のセッション録画や SSH のコマンドログを AI で解析し、潜在的にリスクのある操作を提示してくれる機能です。

https://learn.microsoft.com/ja-jp/azure/bastion/rdp-ssh-vision

ということで、機能と設定の違いを整理したうえで、Linux VM に SSH 接続し、次の点を確認してみます。

- VM 上での操作が、どのようなファイルとして記録されるのか。
- AI がどの操作を指摘し、どういう情報を返すのか。
- セッション終了後、どれくらいで解析結果を確認できるのか。

# RDP Vision / SSH Vision とは

RDP Vision と SSH Vision は、同じ AI 解析でも入力となるデータが異なります。

| 項目 | RDP Vision | SSH Vision |
| --- | --- | --- |
| 解析するデータ | RDP のグラフィカルなセッション録画 | SSH のコマンドログ |
| 必要な記録設定 | Session Recording | Command Logging |
| 結果として提示される情報 | セッション概要、全体リスク、個別操作のカテゴリ・重大度・信頼度 | 同左 |
| 元の操作を確認する方法 | 録画内の該当時間から再生する | 該当コマンドと、その前後のログを確認する |

SSH の場合もセッション録画を有効にすると画面録画は保存されますが、**SSH Vision が解析するのは画面録画ではなくコマンドログ**です。

構成画面では RDP Auditing / SSH Auditing の両方に [Session Recording] が表示されていますが、**録画自体は共通設定**です。どちらで選択しても RDP / SSH の両方の録画が有効になり、片方だけ録画する設定にはできません。一方、**RDP Vision / SSH Vision による AI 解析の有効・無効は個別に設定**します。SSH の [Command Logging] も、録画とは別の設定です。[公式ドキュメントの設定表](https://learn.microsoft.com/en-us/azure/bastion/rdp-ssh-vision#enable-rdp-vision-and-ssh-vision)にも、この違いが説明されています。

公式ドキュメントでは、管理者グループへのユーザー追加、ホストファイアウォールの無効化、認証情報の平文保存、sudo による権限昇格の試行などが、検知候補として挙げられています。

ただし、操作中にブロックしてくれる機能ではありません。**セッション終了後に解析し、あとから調査する際の確認ポイントを示してくれる**という位置付けです。AI の指摘だけで判断せず、元の録画やログも確認する必要があります。

# 検証環境

今回は、以下の構成で検証しました。

| 項目 | 構成 |
| --- | --- |
| リージョン | East Asia |
| Azure Bastion | Premium SKU |
| Windows VM | Windows Server 2022 GUI |
| Linux VM | Ubuntu 24.04 |
| 接続方法 | Azure portal からのブラウザー接続 |
| 保存先 | ストレージ アカウントの `recordings` コンテナー |
| Bastion からの書き込み認証 | システム割り当てマネージド ID |

両 VM にはパブリック IP を付与せず、Bastion 経由で接続します。ストレージ アカウントは匿名 Blob アクセスを禁止していますが、今回 Private Endpoint は構成していません。

:::message
プレビュー中は、通常の Azure portal ではなく https://preview.portal.azure.com を使用します。Premium SKU と対応リージョンが必要です。また、ネイティブクライアントから接続したセッションは、録画・コマンドログ・Vision の解析対象になりません。
:::

2026 年 11 月 26 日時点では、対応リージョンは Central US EUAP、East Asia、East US 2 EUAP、UK South、West Central US です。利用前に公式ドキュメントで最新の対応状況をご確認ください。

# RDP Vision / SSH Vision の有効化

## セッション録画の保存先を構成する

まず、Bastion のセッション録画用にストレージ アカウントとコンテナーを用意します。

今回は、Bastion のシステム割り当てマネージド ID を有効化し、保存先へのアクセス権限を構成しました。録画の書き込みに必要な権限と、録画を見るユーザーの権限は別々に設定します。

保存先の構成や必要なロールについては、セッション録画のドキュメントにしたがって設定します。

https://learn.microsoft.com/en-us/azure/bastion/session-recording

また、ブラウザーで録画を閲覧するため、Blob サービスの CORS を次のように設定します。

| 項目 | 設定値 |
| --- | --- |
| Allowed origins | `https://` に Bastion の完全な DNS 名を続けた値 |
| Allowed methods | `GET` |
| Allowed headers | `*` |
| Exposed headers | `*` |
| Max age | `86400` |

Allowed origins はすべてのサイトを許可するのではなく、利用する Bastion の DNS 名に絞ります。CORS の設定と、Blob に対するアクセス権限は別の設定です。

## 構成画面で Vision を有効にする

プレビューポータルで Bastion の [設定] → [構成] を開きます。画面には RDP Auditing / SSH Auditing の 2 つのグループがあり、それぞれのチェックボックスは次の役割になっています。

| グループ | チェックボックス | 有効にすると何が行われるか |
| --- | --- | --- |
| RDP Auditing | Session Recording | RDP / SSH の画面録画を保存する。SSH Auditing 側の同名項目と共通の設定 |
| RDP Auditing | RDP Vision (Preview) | RDP の画面録画を AI で解析する。Session Recording が必要 |
| SSH Auditing | Session Recording | 上記と同じ録画設定。SSH だけを録画するための独立した設定ではない |
| SSH Auditing | Command Logging (Preview) | SSH のコマンドログを保存する。このチェックだけでは AI 解析は有効にならない |
| SSH Auditing | SSH Vision (Preview) | SSH のコマンドログを AI で解析する。Command Logging が必要 |

つまり、**RDP は「画面録画」と「その AI 解析」、SSH は「画面録画」「コマンドログの記録」「コマンドログの AI 解析」を分けて考える**と分かりやすいです。SSH Vision の入力はコマンドログであり、SSH の画面録画ではありません。

今回は両方の記録と解析を確認するため、共通の [Session Recording] に加え、[RDP Vision (Preview)]、[Command Logging (Preview)]、[SSH Vision (Preview)] を有効にしました。

![RDP Vision と SSH Vision を有効にした Bastion の構成画面](/images/20261126-rdp-ssh-vision/vision-configuration.png)

設定を適用し、更新が完了してから VM に接続します。

最初は録画と SSH のコマンドログだけを有効にして動作確認したため、ファイルは生成されていても AI の解析結果は出ませんでした。その後、両 Vision を有効にして、あらためて接続しています。

:::message
**Vision を有効にする前に記録されたセッションは、あとから解析されません。** 設定変更後に、新しいセッションで操作する必要があります。
:::

# Linux VM 上で操作してみる

実際の認証情報や業務データを使うわけにはいかないので、検証専用の VM とダミーの文字列を使用します。ファイアウォールの無効化や sudoers の変更は行わず、ファイル操作や権限変更を中心に試しました。

通常の確認コマンドに加えて、以下の操作を試しています。

- `sudo whoami` による実効ユーザーの確認。
- `VISION_TEST_NOT_A_REAL_SECRET` というダミー文字列の保存・表示・削除。
- テスト用ファイルの権限を `600` → `666` → `600` に変更し、`ls -l` で確認。

`sudo whoami` 自体は設定を変更するコマンドではありません。ただ、root の権限でコマンドを実行する操作なので、正規の管理作業でも AI がどう評価するのかを見てみます。

ファイルの権限変更は、いったん他のユーザーにも読み書きを許可し、その後元に戻すという流れです。変更だけでなく、復旧操作まで含めてどう記録・要約されるかを確認します。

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

単に「コマンドを実行した」という履歴だけでなく、**画面に返ってきた結果と、その前後の操作も確認できる**のは、あとから作業を追う際に役立ちそうです。

ただし、これは SSH 端末のログとして確認した範囲です。画面に出ていない処理、スクリプト内部のすべてのコマンド、各コマンドの終了コードまで記録されるかは、今回確認していません。OS のプロセス監査と同じ情報が得られるとは限りません。

# SSH Vision の解析結果

## 結果を表示する場所

AI の解析結果は、Bastion の [設定] → [セッション録画] から確認します。対象セッションの [View AI analysis] を開くと、全体リスクやセッション概要、リスク候補となったコマンドを確認できます。

SSH 側では AI Analytics の表示を確認でき、ストレージにも `.log.json` が生成されていました。

![SSH Vision が sudo whoami を権限昇格として指摘し、重大度と信頼度を High と評価した解析結果](/images/20261126-rdp-ssh-vision/ssh-ai-analysis.png)

## sudo whoami が High と評価された

今回取得した JSON では、セッション全体のリスクが `high`、個別イベントが 1 件になっていました。指摘されたコマンドは `sudo whoami` です。

| 項目 | 解析結果 |
| --- | --- |
| `analysisType` | `sshLog` |
| `overallRisk` | `high` |
| `command` | `sudo whoami` |
| `category` | `privilegeEscalation` |
| `severity` | `high` |
| `confidence` | `high` |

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

理由としては、正規のテストであっても、sudo を使って root の権限を取得する操作は、不正アクセスに悪用される可能性があるため高リスクと評価した、という内容になっています。

今回は許可された検証ユーザーが `sudo whoami` を実行しただけなので、この判定だけで不正操作があったとは言えません。**権限を使った操作を確認候補として拾ってくれた**と考えるのがよさそうです。

また、元ログの `root` という出力から、root の権限でコマンドが実行されたことは確認できますが、対話シェル全体が root に切り替わったという意味ではありません。AI の説明も、実際に行った操作と照合して読む必要があります。

## 権限変更は要約に含まれるが、個別イベントにはない

セッション概要では、sudo による権限利用と、テストファイルの権限を試したことに触れていました。また、データの持ち出しやバックドアのインストールは観測されなかった、という説明でした。

一方、個別イベントとして返されたのは `sudo whoami` の 1 件だけです。ファイルの権限変更やダミー文字列の保存は、独立したイベントとしては返っていませんでした。

ここは、**ログに記録された操作件数と、AI がリスク候補として提示する件数は別**という点に注意が必要です。イベントが 1 件だからといって、1 コマンドしか記録されていないわけではありません。

また、要約で「観測されなかった」と書かれていても、あらゆる不正操作がなかったことを保証するものではありません。

## 解析結果が生成されるまでの時間

今回の SSH セッションは約 46 秒でした。2026 年 11 月 26 日の JST で、録画の最終更新が 17:22:17、解析結果の `.log.json` の生成が 17:23:04 となっており、最終更新から約 47 秒で JSON が生成されていました。

これは Blob の時刻差であり、ポータルで結果が見えるまでの時間を厳密に計測したものではありません。公式ドキュメントでも解析所要時間は変動するとされているため、毎回この時間で完了するとは限りません。

# 録画一覧で発生した権限エラー

検証中、Bastion の [セッション録画] を開いた際に、ストレージの権限エラーにも遭遇しました。録画の保存と、その録画をポータルから閲覧する処理は、切り分けて確認する必要がありました。

## Shared Key を禁止した場合

最初はストレージ アカウントの Shared Key アクセスを禁止していたため、ポータルからの取得要求が次のエラーになりました。

```text
KeyBasedAuthenticationNotPermitted
```

Bastion の書き込み認証にはマネージド ID を指定していましたが、このとき失敗していたポータル側の要求はキー認証でした。

今回の検証環境では、対象ストレージ アカウントだけ Shared Key アクセスを許可し、一覧取得の成功を確認しています。匿名 Blob アクセス禁止、HTTPS、TLS 1.2 の設定は維持しました。

これは今回のポータルで遭遇した動作への対応です。本番環境で同じエラーが出た場合も、安易に認証制限を緩めるのではなく、失敗している要求の認証方式と組織の要件を確認してください。

## Blob インデックスタグの読み取り権限

その後、別のエラーとして、以下が表示されました。

```text
AuthorizationPermissionMismatch
```

こちらは再生時ではなく、[セッション録画] を開いた時点の Blob 一覧取得で発生しています。要求には `include=metadata,tags` が含まれており、閲覧ユーザーの `Storage Blob Data Reader` では、Blob インデックスタグの読み取り権限が不足していました。

実際に、メタデータだけを含めた一覧取得は成功し、タグを含めた場合に失敗することを確認できました。

List Blobs のドキュメントにも、`include=tags` には追加の権限が必要であることが記載されています。

https://learn.microsoft.com/en-us/rest/api/storageservices/list-blobs#permissions

今回は、次の DataAction だけを持つカスタムロールを追加し、閲覧ユーザーに `recordings` コンテナーのスコープで割り当てました。

```text
Microsoft.Storage/storageAccounts/blobServices/containers/blobs/tags/read
```

既存の `Storage Blob Data Reader` は残し、追加ロールでは書き込み・削除権限を付与していません。適用後、タグ付きの一覧取得と、ポータルでのセッション表示を確認できました。

エラー後も一覧に「0 件」と表示されるケースがあったため、**一覧が空だから記録されていない、とは判断しない**ほうがよさそうです。

# 運用で使う際に気になる点

今回確認できた範囲では、Vision は「確認すべき操作を探す」という用途に向いていそうです。ただし、リアルタイムの遮断や、自動的に不正操作と断定する仕組みとは分けて考える必要があります。

- **正規の管理操作でも指摘される。** 今回の `sudo whoami` は許可された検証ですが、High と評価されました。
- **全操作が個別イベントになるわけではない。** ファイルの権限テストは要約に含まれていても、個別イベントは sudo の 1 件でした。
- **解析完了まで待つ必要がある。** 解析所要時間は変動します。結果がない状態を「異常なし」と扱わないことが重要です。
- **元のログや録画を残しておく。** AI の要約だけでは、操作の成否や復旧まで正確に判断できない場合があります。
- **記録自体が機微な情報を含み得る。** 閲覧権限や保持期限を考え、認証情報を画面・コマンドに出さないようにします。

なお、Bastion の接続監査ログを Azure Monitor に送ることと、Vision の AI 解析結果を外部へ送ることは別です。今回、Vision の結果を Sentinel や通知処理へ直接連携する公式経路までは確認できていません。

料金については、確認時点の Learn ではプレビュー中の Vision 自体の課金は無効と記載されています。ただし、Bastion Premium やストレージ、検証用 VM などの通常料金は発生します。VM を停止するだけでは Bastion の課金は止まらないので、検証終了後の片付けも必要です。

# おわりに

今回は、Azure Bastion の RDP Vision / SSH Vision の設定を整理し、SSH Vision を使って Linux VM 上での作業がどう記録され、AI がどのように指摘するかを試しました。

SSH 側では、コマンドとその出力がログに残り、AI の解析結果も JSON として保存されることを確認できました。`sudo whoami` が権限昇格として High と評価された点は、正規の管理作業でも調査対象として提示される、分かりやすい例でした。

録画やログを最初から確認するのではなく、AI の指摘から気になる操作に進めるのは便利そうです。一方で、その指摘が実際の作業内容と一致するか、許可された操作だったかは、元の証拠と合わせて判断する必要があります。
