---
title: "Cloudflare 公式 MCP サーバーを Claude につないで、不正アクセスの調査を一度の質問で済ませる"
emoji: "🧭"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["Cloudflare", "mcp", "claude", "security", "chatgpt"]
published: true
---

:::message
この記事は Claude Code で執筆しています。
:::

Cloudflare が公式に提供している MCP サーバー(`https://mcp.cloudflare.com/mcp`)を、Claude(claude.ai / Claude Desktop)につないでみました。
「example.net にはどんな不正アクセスが来ていますか?」と聞くだけで、Claude がセキュリティイベントを集計して分析してくれます。ダッシュボードの画面を何枚も行き来していた調査が、一度の質問で済むようになりました。

この記事では、Cloudflare の MCP サーバーの種類を整理したうえで、Claude への導入手順と実際の使用例を紹介します。
同じ MCP サーバーは **ChatGPT からも、Cloudflare 公式のプラグインで使えます**。こちらもあわせて紹介します。

EC-CUBE のショップを Cloudflare で護る設定については、[EC-CUBE を Cloudflare で不正アクセスから護る](https://zenn.dev/nanasess/articles/cloudflare-eccube) にまとめています。この記事は、その記事の「Cloudflare 公式の MCP サーバーを使う」の続編です。Claude での手順を詳しく扱います。

:::message
この記事の内容は 2026年12月時点のものです。MCP サーバーのツール構成や、Claude・ChatGPT の画面・プランごとの制限は変わることがあります。
:::

## Cloudflare の MCP サーバーを整理する

Cloudflare は複数の MCP サーバーを公開しています。歴史的な経緯もあって種類が多いので、先に整理しておきます。

### 統合版の Cloudflare API MCP サーバーだけで足りる

[公式ドキュメント](https://developers.cloudflare.com/agents/model-context-protocol/cloudflare/servers-for-cloudflare/) では、統合版の Cloudflare API MCP サーバー(`https://mcp.cloudflare.com/mcp`、ソースは [cloudflare/mcp](https://github.com/cloudflare/mcp))を「Cloudflare を扱うのに必要な唯一の MCP サーバー」と位置付けています。
DNS・WAF・Workers・R2・D1・Zero Trust など、**2,500 以上の Cloudflare API のエンドポイント** と、Cloudflare のドキュメントを 1 つのサーバーで扱えます。

### Code Mode: `search` と `execute` の 2 つのツールで API 全体を扱う

2,500 以上の API を 1 つずつツールとして登録すると、ツールの定義だけで AI のコンテキストを使い切ってしまいます。
そこで統合版は **Code Mode** という仕組みを採用しています。

| ツール | 役割 |
|--------|------|
| `search` | Cloudflare API の OpenAPI 仕様を JavaScript で検索し、使うエンドポイントとパラメーターを探す(API は呼ばない) |
| `execute` | JavaScript から `cloudflare.request()` で API を呼び出す |
| `docs` | Cloudflare のドキュメントを検索する |
| `whoami` | 接続しているユーザー・アカウントを確認する |

AI は `search` で API を調べ、`execute` で呼び出すコードを書いて実行します。API の仕様はサーバー側にあり、AI には実行結果だけが返ります。
そのため、API がいくつあってもツールの定義は約 1,000 トークンで済みます。

URL を `https://mcp.cloudflare.com/mcp?codemode=false` にすると、Code Mode ではなく API の操作ごとにツールが登録されます(`docs` と `whoami` は残ります)。
ただし [README](https://github.com/cloudflare/mcp) によると、ツールの定義だけで約 24 万トークンになります。特別な理由がなければ Code Mode のままで使いましょう。

なお、筆者の claude.ai から接続した環境では、上の 4 つのほかに `dns_records`(DNS レコードの一覧)、`workers_diagram`(Worker の構成図)、`d1_studio`(D1 の読み取りクエリ)、`submit_feedback` といったツールも見えていました。よく使う操作を、Code Mode を経由せずに呼べるようにしたツールのようです。

### 製品ごとの MCP サーバーの多くは非推奨になった

以前は製品ごとに MCP サーバーが分かれていました([cloudflare/mcp-server-cloudflare](https://github.com/cloudflare/mcp-server-cloudflare))。
現在は、その多くが統合版に移行するよう案内されています。

| 状態 | MCP サーバー |
|------|--------------|
| **非推奨**(統合版へ移行) | Workers Bindings、Workers Builds、Observability、GraphQL、Radar、DNS Analytics、Logpush、Audit Logs、AI Gateway、AutoRAG |
| 継続 | Documentation、Container、Browser Run、DEX、Cloudflare One CASB など |

非推奨のサーバーのリポジトリには「Please migrate to the Cloudflare API MCP Server at your earliest convenience.」と書かれています。
新しく設定するなら、**統合版だけで十分** です。Documentation などの単体サーバーは、必要になったときに追加すれば構いません。

### Claude のコネクタ一覧の「Cloudflare」と「Cloudflare Developer Platform」

Claude のコネクタディレクトリには、Cloudflare が提供する [「Cloudflare」コネクタ](https://claude.com/ja/connectors/cloudflare) が掲載されています。接続先は統合版の `https://mcp.cloudflare.com/mcp` です。

以前からコネクタを使っている場合は、「**Cloudflare Developer Platform**」という名前のコネクタが残っていることがあります。
名前の似たコネクタが 2 つ並んでいたら、設定画面で接続先の URL を確かめ、`mcp.cloudflare.com/mcp` につながっているほうを使いましょう。

## Claude に導入する

### 方法 1: コネクタディレクトリから追加する(おすすめ)

一番簡単なのは、コネクタディレクトリから公式の「Cloudflare」コネクタを追加する方法です。

1. claude.ai または Claude Desktop で、**設定 → コネクタ** を開く
2. **コネクタを参照**(Browse connectors)から「Cloudflare」を探して追加する
3. **連携/接続**(Connect)を押すと Cloudflare の認可画面が開くので、権限を選んで許可する

<!-- TODO: コネクタディレクトリの Cloudflare コネクタのスクリーンショット -->

### 方法 2: カスタムコネクタとして URL を登録する

`?codemode=false` を付けたい、API トークンで接続したいなど、接続の設定を変えたい場合は、カスタムコネクタとして登録します。
手順は [Claude のドキュメント](https://claude.com/docs/connectors/custom/add-unlisted) と [ヘルプセンター](https://support.claude.com/en/articles/11175166) に載っています。

**Free / Pro / Max プランの場合**(Free プランはカスタムコネクタを 1 つまで)

1. **設定 → コネクタ** を開き、**カスタムコネクタを追加**(Add custom connector)を選ぶ
2. URL に `https://mcp.cloudflare.com/mcp` を入力する
3. 名前とサインイン方法を確認して追加し、**連携/接続** を押して認可する

**Team / Enterprise プランの場合**

カスタムコネクタは組織の **Owner** が追加します(Enterprise では、管理権限を持つカスタムロールのメンバーも追加できます)。

1. Owner が **組織設定 → コネクタ** で、カスタムコネクタとして URL を登録する
2. メンバーは、自分のコネクタ一覧に「カスタム」と表示されたコネクタを **連携/接続** して、各自の Cloudflare アカウントで認可する

<!-- TODO: カスタムコネクタ登録画面のスクリーンショット (ID 類はマスク) -->

### 認可画面では「Read only」を選ぶ

初めて接続すると、Cloudflare の認可画面が開き、AI に与える権限(スコープ)を選べます。

![](/images/cloudflare-eccube/mcp_oauth_scopes.png)
*認可画面(ChatGPT から接続したときのもの。Claude からも同じ画面が開きます)*

- **Minimal**: 必須の権限だけで接続する。足りない権限は、必要になったときに追加で承認を求められる
- **Read only**: 設定の読み取りのみ
- **Full access**: 設定の変更を含むすべての権限

**普段は Read only がおすすめです。** 後述する不正アクセスの調査のような使い方なら、読み取りだけで十分です。
対象のアカウントやゾーンを限定したい場合は、許可する権限を細かく選ぶこともできます。

### OAuth ではなく API トークンで接続する

統合版は、Cloudflare の API トークンを `Authorization: Bearer <トークン>` ヘッダーで渡す接続にも対応しています。
対象のゾーンや権限を、Cloudflare のダッシュボードで作るトークンの側で厳密に絞りたい場合に便利です。

Claude のカスタムコネクタでは、サインイン方法に API キーを選び、送り方を「Authorization: Bearer」にすると、トークンをヘッダーで送れます。
API トークンを作るときの注意点は次のとおりです([README](https://github.com/cloudflare/mcp) より)。

- Account の API トークンを使う場合は、「Account Resources: Read」の権限が必要
- クライアント IP アドレスで制限した API トークンは使えない(接続元が Anthropic のクラウドのため、どちらにせよ IP は固定できません)

:::message alert
API トークンは、**チャットに貼り付けて AI に渡してはいけません。** 会話の履歴に残ります。コネクタの設定画面に直接入力しましょう。
:::

### カスタムコネクタは Desktop・Web・モバイルのどこからでも使える

Claude のコネクタ(リモート MCP)は、**手元の PC ではなく Anthropic のクラウドから MCP サーバーに接続します。**
一度追加すれば、claude.ai(Web)、Claude Desktop、モバイルアプリのどれからでも同じコネクタを使えます。外出先でスマートフォンから「今日の攻撃の状況は?」と聞くこともできます。

一方、Claude Desktop の `claude_desktop_config.json` に `mcp-remote` などで MCP サーバーを書く方式は、手元の PC から接続するローカルの設定です。その PC の Claude Desktop からしか使えません。
統合版のようにインターネットに公開されたリモート MCP サーバーなら、コネクタとして追加する方が手軽です。

### Claude Code でもそのまま使える

claude.ai のアカウント(Pro / Max / Team など)でログインしている Claude Code には、**claude.ai で追加したコネクタが自動で読み込まれます**([Claude Code のドキュメント](https://code.claude.com/docs/en/mcp))。
claude.ai で Cloudflare コネクタを追加して認可しておけば、Claude Code 側で設定しなくても同じツールを使えます。接続の状態は、Claude Code の中で `/mcp` を実行すると確認できます。

この記事も、claude.ai で追加した Cloudflare コネクタを Claude Code から使って下調べをしています。

ただし、API キー(`ANTHROPIC_API_KEY`)や、Amazon Bedrock などのクラウドプロバイダー経由で Claude Code を使っている場合は、claude.ai のコネクタは読み込まれません。
その場合や、Cloudflare の Skills もまとめて入れたい場合は、Cloudflare の [手順](https://developers.cloudflare.com/agent-setup/claude-code/) どおりプラグインを入れます。

```text
/plugin marketplace add cloudflare/skills
/plugin install cloudflare@cloudflare
```

MCP サーバーだけを登録する場合は次のとおりです。

```bash
claude mcp add --transport http cloudflare https://mcp.cloudflare.com/mcp
```

claude.ai のコネクタを Claude Code では使いたくない場合は、`ENABLE_CLAUDEAI_MCP_SERVERS=false claude` のように起動するか、設定ファイルで `"disableClaudeAiConnectors": true` にします。

### ChatGPT でも Cloudflare 公式プラグインで同じことができる

ChatGPT にも、Cloudflare, Inc. が提供する [Cloudflare プラグイン](https://chatgpt.com/plugins/plugin_asdk_app_6abc2a9552748191b465859a06e90da3) があります。
接続先は Claude のコネクタと同じ統合版の `https://mcp.cloudflare.com/mcp` なので、この記事で紹介する使い方は ChatGPT でもそのまま試せます。

1. ChatGPT の **プラグイン** のディレクトリで「Cloudflare」を探す
2. **Install plugin** でインストールし、**Connect** で Cloudflare の認可画面を開く
3. Claude のときと同じように、権限(Read only など)を選んで許可する

プラグインの一覧には、ChatGPT のどのプランからでもアクセスできます。ただし、個々のプラグインを使えるかどうかは、プランやワークスペースの設定によって変わります([ChatGPT のヘルプ](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt))。
ChatGPT では **プラグイン → + → カスタム MCP サーバーを追加** で、URL を直接登録することもできます(Business / Enterprise / Edu プラン)。

## 使用例: 「example.net の不正アクセス攻撃はどのようなものがありますか?」

ここからは、実際に Claude に聞いてみた例です。ドメイン名、IP アドレス、ゾーン ID などは伏せています。

<!-- TODO: 実際の会話のスクリーンショット (匿名化済み) -->

### 質問するだけで、Claude が集計の方法を考える

質問は、次の一文だけです。

> example.net の不正アクセス攻撃はどのようなものがありますか?

Claude は、まず `search` で Cloudflare の API を調べ、セキュリティイベントは GraphQL Analytics API の `firewallEventsAdaptiveGroups` で集計できることを見つけました。
次に `execute` でクエリを組み立て、直近 24 時間のセキュリティイベントを次の切り口で集計しました。

- どのルールが反応したか(WAF マネージドルール、カスタムルール、レート制限など)
- どのパスが狙われたか
- どの国・どの IP アドレスから来たか
- どの User-Agent か

Claude が組み立てたクエリは、おおむね次のような形です。

```graphql
query ($zoneTag: string, $since: Time, $until: Time) {
  viewer {
    zones(filter: { zoneTag: $zoneTag }) {
      firewallEventsAdaptiveGroups(
        limit: 50
        filter: { datetime_geq: $since, datetime_lt: $until }
        orderBy: [count_DESC]
      ) {
        count
        dimensions {
          action
          source
          ruleId
          description
          clientRequestPath
          clientCountryName
        }
      }
    }
  }
}
```

切り口を変えながら、このようなクエリを何度か実行し、結果をまとめて報告してくれます。
クエリを書くのも、ゾーン ID を調べるのも Claude に任せられます。質問する側は GraphQL のスキーマを知らなくても構いません。

### 見つかった傾向

報告された主な内容は次のとおりです。

**1. 設定ファイルや秘密情報を狙うスキャン**

`/.env`、`/debug.log`、`/.git/config` などへのアクセスが、多数の IP アドレスから来ていました。
フレームワークの設定ファイルやリポジトリの情報が公開されていないか探す、典型的な自動スキャンです。

**2. 非公開の環境への外部からの探り**

一般には公開していない環境のホスト名に、外部からのアクセスが来ていました。
こちらは、カスタムルールでブロックできていることを確認できました。

**3. 社内向けツールへの大量のクローリングと、WAF の誤検知**

社内向けに公開している Web ツールに、クローラーから大量のアクセスが来ていました。
あわせて、WAF のマネージドルールが、そのツールの正当な URL にも反応していることがわかりました。攻撃ではなく、誤検知です。

**4. 公開されたままのサンプルファイル**

公開ディレクトリに置かれたままのサンプルファイルが、SEO ツールのクローラーに延々とクロールされていました。
攻撃ではありませんが、本来公開しておく必要のないファイルです。

**5. 検証用に作ったルールが、Webhook を止めていた**

一番の収穫はこれです。
検証のために作ったカスタムルールが、外部サービスから届く **Webhook にまでチャレンジ(人間かどうかの確認)をかけていました。**
Webhook はプログラムからのリクエストなので、チャレンジを突破できません。つまり、Webhook が届いていなかったことになります。

ルールが「ブロック」ではなく「チャレンジ」だったので、ダッシュボードで攻撃の件数を眺めているだけでは気づきにくい設定ミスです。
「どのルールが、どのパスに、どの User-Agent に反応したか」を突き合わせて分析してくれたからこそ見つかりました。

### ダッシュボードを行き来する作業が、一度の質問で済む

同じ調査をダッシュボードでやろうとすると、セキュリティイベントの画面でフィルターを何度も切り替え、ルールの設定画面と見比べることになります。
今回は、質問を一度しただけで、Claude が集計の方法を考え、結果を突き合わせて、気になる点を挙げてくれました。

「このルールはどの URL に反応している?」「この IP アドレスは他のゾーンにも来ている?」といった追加の質問も、そのまま会話で続けられます。

## Claude Code なら cf CLI という選択肢もある

Claude Code のように手元のターミナルで動く AI エージェントなら、MCP のほかに、Cloudflare 公式の CLI である [cf](https://developers.cloudflare.com/cf/) を使う方法もあります。
cf は Cloudflare の API から生成された 2,900 以上のコマンドを持ち、DNS や WAF のルールセットの操作から Workers の開発・デプロイまでを 1 つのコマンドで扱えます。Wrangler の後継という位置付けです。

```bash
npm install --global cf
cf auth login                                   # ブラウザで認可する
cf cli search "list DNS records for a zone"     # やりたいことからコマンドを探す(認証不要)
```

### MCP と cf の比較

実際に両方を使ってみた比較です(2026年12月、cf 1.1.0)。

| | MCP(コネクタ) | cf CLI |
|---|---|---|
| 使える場所 | claude.ai・Claude Desktop・モバイル・Claude Code | Claude Code など、ターミナルで動くエージェントだけ |
| 必要なもの | コネクタの追加だけ | Node.js と cf のインストール |
| 調査の自由度 | `execute` で任意の API を呼べる。GraphQL Analytics も使える | 用意されたコマンドの範囲。分析は SQL API(`cf sql query`) |
| 変更の前の確認 | なし。呼んだ時点で本番に反映される | `--dry-run` で、送るリクエストを確認できる |
| 安全装置 | クライアント側の確認(ツールごとの承認) | 対話できない環境では、`--force` の無い削除は中止される |
| 権限の絞り方 | 認可画面で Read only を選べる | 認可画面の「Edit Permissions」で Read only を選べる。権限を絞った API トークンを `CLOUDFLARE_API_TOKEN` で渡すこともできる |
| 結果の扱い | 会話の中に返る | JSON で標準出力に出るので、`jq` やスクリプトで扱える |

cf の `--dry-run` は便利ですが、表示されるのは「これから送るリクエスト」です。今の設定との差分ではないので、Terraform の `plan` の代わりにはなりません。

### セキュリティイベントの分析は MCP のほうが向いている

この記事の使用例を、cf で再現できるか試しました。
cf には GraphQL Analytics を呼ぶコマンドが無く、代わりに SQL で分析データを問い合わせる `cf sql query` があります。

```bash
cf sql query "SELECT securityAction, COUNT(*) AS requests
  FROM events.httpRequests
  WHERE zoneTag = '<ゾーン ID>' AND timestamp >= NOW() - INTERVAL '24' HOUR
  GROUP BY securityAction ORDER BY requests DESC LIMIT 10 FORMAT JSON"
```

`events.httpRequests` には、`securityAction`(ブロック・チャレンジなど)、`clientRequestPath`、`userAgent`、`wafAttackScore`、`botScore` などの列があり、「どのパスへのリクエストがブロックされたか」といった集計はできます。
一方で、**どのルールが反応したか(ルール ID・ルール名)や、攻撃元の IP アドレス・国の列はありません。** 使用例の「検証用に作ったルールが Webhook を止めていた」は、ルールとパス・User-Agent を突き合わせて見つかったものなので、cf では再現できませんでした。
また、`cf sql datasets` で使えるデータセットを一覧しても、ファイアウォールイベントのデータセットは見当たりませんでした。

**調査は MCP、Workers の開発や決まった操作のスクリプト化は cf、本番の設定変更は Terraform** という使い分けがよさそうです。

### WSL2 では cf の認証情報が平文のファイルに保存される

筆者の WSL2(NixOS-WSL)環境で `cf auth login` を実行すると、次の警告が表示されました。

```text
▲  OS keyring storage is unavailable. OAuth credentials will be stored in a plaintext file.
```

cf は認証情報を OS のキーリング(パスワードなどを安全に保管する仕組み)に保存しようとします。キーリングが使えない環境では、`~/.config/cloudflare/config/default.json` に **平文で** 保存されます。
WSL2 では、Linux 側でキーリングのサービスが動いていないことが多く、この状態になりがちです。

`cf auth login` の認可画面では、まず許可するアカウントを選びます。「Grant access to all accounts」をオンにすると、今後追加されるアカウントも含めて、すべてのアカウントが対象になります。
次の画面には要求される権限の一覧があり、**権限を編集せずに「Authorize」を押すと、書き込みを含む 477 の権限がまとめて許可されます**(筆者の環境では、ログイン後に「478 granted」と表示されました)。
「**Edit Permissions**」を開くと、MCP の認可画面と同じように「**Read only**」と「Full access」を選べます。API トークンを作成・変更できる権限(Sensitive scopes)は、初期状態でオフです。

筆者の環境で Read only を選んでログインし直すと、許可された権限は 231 になり、`cf auth scopes` で見るとほぼすべてが `read` / `metadata_read` でした。この状態でも、前述の `cf sql query` による集計は問題なく動きました。

権限を編集しないままログインすると、書き込みまでできる認証情報が平文のファイルに残ることになります。次のような対策をおすすめします。

- **`cf auth login` を使わず、権限を絞った API トークンを実行時にだけ渡す。** cf は環境変数 `CLOUDFLARE_API_TOKEN` を保存済みのログインより優先します。[EC-CUBE を Cloudflare で不正アクセスから護る](https://zenn.dev/nanasess/articles/cloudflare-eccube) で紹介した 1Password CLI を使えば、トークンをディスクに残さずに済みます。

  ```bash
  op run --env-file=.env.tpl -- cf sql query "..."
  ```

- **平文での保存を許さない。** `CLOUDFLARE_AUTH_USE_KEYRING=true` を設定すると、キーリングが使えない環境ではログインがエラーで止まり、平文のファイルは作られません。Linux では、キーリングを使うのに `secret-tool`(libsecret)が必要です。

  ```text
  ┌ Error
  │ CLOUDFLARE_AUTH_USE_KEYRING is set but `secret-tool` is required for OS keyring storage on Linux but is not installed.
  ```

- **`cf auth login` を使う場合は、対象のアカウントを絞り、「Edit Permissions」で Read only を選ぶ。** 調査だけなら、書き込みの権限は要りません。許可した内容は、Cloudflare のダッシュボードの My Profile → Access Management → Connected Applications から確認・取り消しできます。
- **使い終わったら `cf auth logout` でログアウトする。**

## 注意点

### MCP 経由の変更は、その場で本番に反映される

:::message alert
**MCP 経由の変更は、その場で本番に反映されます。**
Terraform の `plan` のように、反映前に差分を確認する仕組みはありません。
:::

今回のように Webhook を止めているルールが見つかっても、その場で Claude に「直して」と頼むのはおすすめしません。
**調査は MCP(Read only)で、変更は Terraform で差分を確認してから** という使い分けをおすすめします。
Terraform での管理方法は、[EC-CUBE を Cloudflare で不正アクセスから護る](https://zenn.dev/nanasess/articles/cloudflare-eccube) で紹介しています。

どうしても MCP で変更する場合は、Full access の権限で接続し直す必要があります。
書き込みの前に必ず確認を求める設定にしておきましょう(Claude では、コネクタのツールごとに「常に確認する」を選べます)。

### 記事や共有の際は、ID や IP アドレスを伏せる

Claude の回答には、ゾーン ID・アカウント ID・攻撃元の IP アドレス・ルールの ID などがそのまま含まれます。
ブログや社内のチャットに貼るときは、これらを伏せるかマスクしましょう。

## まとめ

- Cloudflare の MCP サーバーは、**統合版の `https://mcp.cloudflare.com/mcp` だけで十分**。製品ごとのサーバーの多くは非推奨になった
- Claude では、コネクタディレクトリの「Cloudflare」コネクタか、カスタムコネクタで追加する。一度追加すれば Web・Desktop・モバイル、さらに Claude Code からも使える
- ChatGPT でも、Cloudflare 公式のプラグインで同じ MCP サーバーを使える
- 認可画面では **Read only** を選び、調査は MCP、変更は Terraform で
- Claude Code なら cf CLI も使える。`--dry-run` で確認できるのが利点だが、セキュリティイベントの分析は MCP のほうが向いている。WSL2 では認証情報が平文で保存されるので、API トークンを実行時に渡す
- 「どんな攻撃が来ている?」と聞くだけで、人が見落としやすい設定ミスまで見つけてくれることがある

ダッシュボードを開く前に、まず Claude に聞いてみる。そんな使い方が当たり前になりそうです。

## 参考資料

- [Cloudflare's own MCP servers(Cloudflare Docs)](https://developers.cloudflare.com/agents/model-context-protocol/cloudflare/servers-for-cloudflare/)
- [cloudflare/mcp](https://github.com/cloudflare/mcp)
- [cloudflare/mcp-server-cloudflare](https://github.com/cloudflare/mcp-server-cloudflare)
- [Claude のコネクタ: Cloudflare](https://claude.com/ja/connectors/cloudflare)
- [Get started with custom connectors using remote MCP(Claude Help Center)](https://support.claude.com/en/articles/11175166)
- [Add unlisted connectors(Claude Docs)](https://claude.com/docs/connectors/custom/add-unlisted)
- [Plugins in ChatGPT(OpenAI Help Center)](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt)
- [Cloudflare CLI (cf)(Cloudflare Docs)](https://developers.cloudflare.com/cf/)
- [SQL API の Datasets(Cloudflare Docs)](https://developers.cloudflare.com/analytics/sql-api/datasets/)
- [Querying Firewall Events with GraphQL(Cloudflare Docs)](https://developers.cloudflare.com/analytics/graphql-api/tutorials/querying-firewall-events/)
