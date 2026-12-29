---
title: "EC-CUBE を Cloudflare で不正アクセスから護る"
emoji: "🔥"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["eccube", "security", "Cloudflare", "claudecode"]
published: true
---

:::message
**2026年12月に、最新の Cloudflare の画面構成・機能に合わせて更新しました。** 変更点は [GitHub の変更履歴](https://github.com/nanasess/zenn-content/commits/main/articles/cloudflare-eccube.md) をご覧ください。スクリーンショットは2023年当時のものです。
更新部分は Claude Code で執筆しています。
:::

2023年もあと少し。この1年を振り返ってみると、EC-CUBEユーザーグループの勉強会でセキュリティの話ばかりしていた気がします。
クレジットマスター攻撃をはじめとした不正アクセスが激増し、本当に他人事ではない時代になってきました。

EC-CUBE4.2系には2要素認証やスロットリングをはじめとしたセキュリティ関連の新機能が追加されていってますが、2系や3系には追加されていません。
しかし、2系や3系から4系へのリニューアルは多額のコストや時間もかかり、現実的に難しい店舗も多いです。
また、最近はクレジットカードの加盟店審査も厳しくなり、セキュリティチェックリストの提出を求められる場合もあり、セキュリティ要件を満たせないために加盟店契約を断念せざるを得ないケースも耳にします。

現在EC-CUBE2系/3系/4系を運用中の店舗に Cloudflare を導入して、不正アクセスから保護するノウハウが蓄積されてきましたので、ご紹介したいと思います。

ちなみに、 Cloudflare の Freeプランは無料です。
Proプランは年払いで$20/月、月払いで$25/月です(2026年12月時点)。
Freeプランでも必要最低限の保護はできますが、大量の個人情報を扱うEC-CUBEでは Pro プランをおすすめします。
月払いの$25/月(1ドル155円として約3,900円/月)の捻出を悩まれる方が多いです。
今まで大丈夫だったからという理由から導入を見送った店舗で、不正アクセス被害が発生していたりします。
不正アクセス被害に遭うと、多くのお金・時間・信用が失われます。
保険だと思って、 Pro プランの導入をおすすめします。
(前置きが長くてすみません)

Cloudflare の登録方法は[こちらを参考にしてください](https://zenn.dev/taketakekaho/articles/5f72f4c58ab0ba)。

導入にあたってセキュリティが大幅に強化されますが、悪質ではない通常のアクセスを誤認して、ブロックしてしまう場合がありますのでご注意ください。
設定方法がわからない場合は、技術者の方にご相談いただくか、この記事のコメント欄などでご連絡ください。

以下で紹介する方法は、EC-CUBE2系、3系のみではなく、4系でも有効です。
EC-CUBE4系になって、セキュリティに関連する様々な機能が強化されていますが、主に **「攻撃を受けても発動しない」** ようにする対策です。
Cloudflare は **「攻撃がサーバーに到達しない」** ようにする対策です。
EC-CUBE4系をご利用の方もEC-CUBE本体機能のみでは常に攻撃に晒されている状況です。
ぜひ Cloudflare をご活用ください。

:::message
2026年12月時点の Cloudflare のダッシュボードでは、カスタムルールとレート制限ルールは **セキュリティ → セキュリティルール** の **ルールを作成** から、管理ルール・スーパーボットファイトモード・AI クローラーの設定などは **セキュリティ → 設定** から行います。以下の手順もこの画面構成で書いています。
:::

## 各種設定方法

### (Freeプラン) まずはオリジンサーバーへの直接アクセスを塞ぐ (Cloudflare Tunnel)

この記事で紹介する WAF や Zero Trust は、**アクセスが Cloudflare を経由したときにしか効きません。**
サーバー(オリジン)の 80/443 番ポートがインターネットに開いていると、攻撃者はオリジンの IP アドレスに直接アクセスして、Cloudflare の保護をまるごと迂回できます。
オリジンの IP アドレスは、Cloudflare 導入前の DNS の履歴や、サーバーから送信したメールのヘッダーなどから意外と簡単に見つかります。

「ファイアウォールで Cloudflare の IP アドレス帯からのアクセスだけを許可する」という対策もよく紹介されますが、これでは不十分です。
攻撃者が自分の Cloudflare アカウントにドメインを登録し、そこからあなたのオリジンの IP アドレスへプロキシさせると、Cloudflare の IP アドレス帯から届くため、ファイアウォールを通過してしまいます。
Cloudflare Workers を使った攻撃も、同じように Cloudflare の IP アドレス帯から届きます。
`.htaccess` で Cloudflare の IP アドレス帯だけを許可する場合も同じです。

そこでおすすめなのが **[Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/)** です。全プランで無料で使えます。
サーバー内で動かす `cloudflared` というコネクタが Cloudflare に向けて外向きの接続を張り、Web へのアクセスはその接続を通ってサーバーに届きます。
外からサーバーに入ってくる経路が不要になるため、**80/443 番ポートを閉じられます。**

```
訪問者 → Cloudflare (WAF / Zero Trust) → Tunnel → cloudflared (サーバー内) → Apache / nginx
ファイアウォール: 80/443 は閉じる (SSH などの管理用ポートのみ)
```

設定は Zero Trust → ネットワーク(Networking) → Tunnels の **Create a tunnel** から行います。
表示されるコマンドでサーバーに `cloudflared` をインストールし、Routes タブの **Add route → Published application** でショップのホスト名(`www` 付きのホスト名を使っている場合はそれも)とサーバー内の転送先(`https://localhost:443` など)を設定します。
DNS レコードは Tunnel を指す CNAME に置き換わります。

転送先を `https://localhost:443` のように HTTPS にする場合は、TLS の設定も必要です。
`cloudflared` は既定で転送先のホスト名(`localhost`)で証明書を検証するため、`example.com` の証明書とは名前が一致せず、接続に失敗します。
Published application の追加設定(Additional application settings)の TLS で、次のどちらかを設定してください。

- **Origin Server Name** にショップのホスト名(`example.com` など)を設定する。オリジンに正規の証明書がある場合はこちらです。Apache / nginx が SNI でバーチャルホストを選べるようにもなります。
- オリジンの証明書が自己署名の場合は、**Origin Server Name** に加えて **No TLS Verify** を ON にする。`cloudflared` とオリジンは同じサーバー内でつながるので、証明書を検証しなくても通信が外に出ることはありません。

あわせて、SSL/TLS → エッジ証明書(Edge Certificates)の **常に HTTPS を使用(Always Use HTTPS)** を ON にしてください。
転送先を `https://localhost:443` にすると、`http://` でのアクセスも Tunnel を通って 443 番ポートに届きます。Apache / nginx の 80 番ポート側に書いた https へのリダイレクトは通らないため、ON にしないと `http://` のままページが表示されてしまいます。

:::message alert
**Cloudflare Tunnel は共有レンタルサーバーでは使えません。**
`cloudflared` を常駐させたり、ファイアウォールで 80/443 番ポートを閉じたりするには、サーバーの管理者権限が必要です。
共有レンタルサーバーをお使いの場合は、後述の **[秘密のヘッダーで直接アクセスを拒否する方法](#共有レンタルサーバーでは秘密のヘッダーで直接アクセスを拒否する)** を設定してください。
EC サイトのように大量の個人情報を扱う場合は、管理者権限のある **VPS やクラウド(AWS・Azure・Google Cloud など)の利用を推奨します。**
:::

導入時の注意点です。

- **`www` 付きと無しなど、ショップに届くホスト名はすべて Tunnel 経由にします。** 1つでも A レコードのまま残すと、そこから迂回されます。
- **アクセス元の IP アドレスがすべて `127.0.0.1` に見えるようになります。** Apache なら `mod_remoteip` で `CF-Connecting-IP` ヘッダーから本来の IP アドレスを復元してください。復元しないと、EC-CUBE の管理画面の IP 制限やアクセスログが正しく動かなくなります。
- `cloudflared` を更新・再起動している間(数秒〜30秒程度)はサイトにつながらなくなります。更新は深夜など、アクセスの少ない時間帯に行いましょう。
- 80/443 番ポートを閉じるのは、Tunnel 経由で表示できることを確認してからにしましょう。

#### 共有レンタルサーバーでは秘密のヘッダーで直接アクセスを拒否する

Cloudflare Tunnel を使えない共有レンタルサーバーでは、**Cloudflare がオリジンへ送るリクエストに秘密の文字列を入れたヘッダーを付け、そのヘッダーが無いアクセスを `.htaccess` で拒否する** 方法をおすすめします。
Cloudflare のドキュメントでも、オリジンを保護する方法の1つ(HTTP Header Validation)として[紹介されています](https://developers.cloudflare.com/fundamentals/security/protect-your-origin-server/)。全プランで使えます。

IP アドレス帯で絞る方法と違い、攻撃者が自分の Cloudflare アカウントや Workers からオリジンに直接アクセスしても、秘密の文字列を知らなければ拒否されます。

1. SSL/TLS の暗号化モードを **フル(厳密)** (Full (strict))にします。サーバーの証明書の都合で使えない場合も、最低でも **フル** にしてください。**フレキシブル** では、Cloudflare からサーバーまでの通信が暗号化されず、秘密の文字列も平文で流れます。
2. 推測できない長い文字列を作ります。
   ```bash
   openssl rand -hex 32
   ```
3. Cloudflare の **ルール → 概要** の **ルールを作成 → リクエスト ヘッダー変換ルール**(Request Header Transform Rule)で、次のルールを作成してデプロイします。
   - 受信リクエストが一致する場合: すべての受信リクエスト
   - リクエスト ヘッダーを変更: 静的に設定(Set static)
   - ヘッダー名: `X-Origin-Secret` (任意の名前。`cf-` や `x-cf-` で始まる名前は使えません)
   - 値: 2 で作った文字列
4. ショップの公開ディレクトリの `.htaccess` の先頭に、次の1行を追加します(Apache 2.4 以降)。
   ```apache:.htaccess
   Require expr "%{HTTP:X-Origin-Secret} == '<2 で作った文字列>'"
   ```

**必ず 3 → 4 の順に設定してください。** 逆にすると、すべてのお客様のアクセスが 403 になります。
訪問者が同じ名前のヘッダーを付けて送ってきても、Cloudflare が正しい値で上書きするため、通常のアクセスには影響しません。

設定後は、Cloudflare を経由したアクセスでショップが表示されることと、次のコマンドでオリジンに直接アクセスすると `403` になることを確認します。

```bash
# 画像などの静的なファイルの URL でも確認する
curl -sk -o /dev/null -w '%{http_code}\n' --resolve example.com:443:<オリジンの IP アドレス> https://example.com/
```

次の点に注意してください。

- **既存の `Require` の行を確認する。** 同じ `.htaccess` に `Require all granted` などがあると、「どれか1つを満たせば許可」という扱いになり、秘密のヘッダーが無くても通ってしまいます。サブディレクトリの `.htaccess` に `Require` がある場合も、そのディレクトリではそちらが優先されます。
- **公開ディレクトリが複数ある場合は、すべてに設定する。** サブドメインなどで公開ディレクトリが分かれていると、設定していない方は直接アクセスできるままです。
- **静的なファイルが `.htaccess` を通らないサーバーがある。** 画像や CSS を Apache の手前で配信しているサーバーでは、それらには効きません。PHP へのアクセスが拒否されていることを必ず確認してください。
- **Cloudflare を経由しない正規のアクセスも拒否される。** DNS のプロキシがオフ(DNS のみ)のホスト名や、サーバーの IP アドレス・初期ドメイン宛ての決済代行会社からの通知・監視などがないか、事前に確認しましょう。

:::message alert
**秘密の文字列が `.htaccess` に平文で残るのが、この方法の欠点です。**
`.htaccess` を読まれると、オリジンに直接アクセスされるおそれがあります。

- 文字列はほかのパスワードと使い回さず、`.htaccess` を公開リポジトリにコミットしないでください。`.htaccess` のバックアップを `.htaccess` 以外の名前で公開ディレクトリに置くと、外から読めることがあります。
- ヘッダーは PHP にも渡ります。`phpinfo()` やデバッグ画面を公開しないでください。
- 漏れた疑いがあるときは、文字列を変更します。`.htaccess` に新しい文字列の `Require` の行を追加 → Cloudflare のルールの値を変更 → 古い行を削除、の順にすると、サイトを止めずに変更できます。

また、リクエストはサーバーまで届いてから拒否されるため、大量のアクセスによる負荷は防げません。Tunnel を使える環境では Tunnel をおすすめします。
:::

### (Freeプラン) 30秒で CAPTCHA(マネージドチャレンジ)を設定する

クレジットマスター攻撃対策として、reCAPTCHA を導入されるショップが増えています。
導入に際し、有料プラグインを使用するか、プログラム改修が必要なため、少々敷居が高いです。
Cloudflare を使用すれば、ノーコードで reCAPTCHA に相当する bot 判定(マネージドチャレンジ)を実現できます。

セキュリティ → セキュリティルールの **ルールを作成 → カスタムルール** で、以下のルールを作成します。
「式を編集」から、次の式を直接入力します。

```
(
  (http.request.uri.path contains "/shopping/" or ends_with(http.request.uri.path, "/shopping"))
  or (http.request.uri.path contains "/mypage/" or ends_with(http.request.uri.path, "/mypage"))
  or (http.request.uri.path contains "/entry/" or ends_with(http.request.uri.path, "/entry"))
  or (http.request.uri.path contains "/forgot/" or ends_with(http.request.uri.path, "/forgot"))
  or (http.request.uri.path contains "/contact/" or ends_with(http.request.uri.path, "/contact"))
  or (http.request.uri.path contains "/products/review")
  or (http.request.uri.path contains "/product_review/")
)
and not (
  (starts_with(http.request.uri.path, "/user_data/") or starts_with(http.request.uri.path, "/upload/") or starts_with(http.request.uri.path, "/html/"))
  and http.request.uri.path.extension in {"gif" "jpg" "jpeg" "png" "webp" "avif" "svg" "ico" "css" "js" "map" "woff" "woff2" "ttf" "pdf"}
  and not http.request.uri.path contains ".php"
)
```

![](/images/cloudflare-eccube/managed_challange.png)
*画像は2023年当時の設定です。現在は上記の式をおすすめします。*

- ルール名: 購入/会員/お問い合わせ マネージドチャレンジ (など任意のルール名)
- アクションを選択する: マネージドチャレンジ

この設定をすることで、購入フローやマイページ、会員登録、パスワード再発行、お問い合わせ、商品レビューの投稿で、 bot からのアクセスかどうかを判定する CAPTCHA が表示されます。
パスワード再発行(`/forgot`)は、メールアドレスを入力するとメールが送信されるため、bot に狙われやすい画面です。大量のメールを送りつけられたり、登録済みのメールアドレスを探られたりしないよう、あわせて保護しておきましょう。
会員登録(`/entry`)・お問い合わせ(`/contact`)・商品レビュー(EC-CUBE2系の `/products/review.php`、EC-CUBE4系の商品レビュープラグインの `/product_review/`)も、スパムの投稿に狙われやすい画面です。

パスを「`/shopping/` を含む、または `/shopping` で終わる」の形で指定しているのは、次のすり抜けや巻き込みを防ぐためです。

- 「`/shopping` を含む」だけでは、`/shopping.php` のように名前が `/shopping` で始まる別のページまで対象になります。
- 「`/shopping/` で始まる」(`starts_with`)では、EC-CUBE3系/4系の `/index.php/shopping/` のようにフロントコントローラーを経由した URL ですり抜けられます。EC-CUBE4系の `/shopping` のように、末尾にスラッシュの無い URL も取りこぼします。

`//shopping/` のようにスラッシュを重ねた URL は、URL 正規化の種類が「Cloudflare」なら `/shopping/` にまとめられてから評価されます(後述)。まとめられない設定の場合も、「含む」で指定しているので一致します。

この形なら、EC-CUBE を `/shop/` などのサブディレクトリに置いている場合も一致します。正規表現(`matches`)は Business プラン以上でしか使えないため、`contains` と `ends_with()` を組み合わせています。

後半の `and not (...)` は、**テーマやアップロードした画像を巻き込まない** ための除外です。
`/shopping/` を含むという条件は、`/user_data/packages/default/img/shopping/` のような画像のディレクトリにも一致します。画像の読み込みではチャレンジの画面を表示できないため、除外しないと、チャレンジをまだ通過していないお客様に画像が表示されません。

- 拡張子だけで除外しないでください。EC-CUBE2系では `/shopping/index.php/x.gif` のように、スクリプトの後ろに拡張子を付けた URL でも `index.php` が動くため、すり抜けられます。そのため、ディレクトリを絞り、`.php` を含むパスも除外の対象から外しています。
- EC-CUBE をサブディレクトリに置いている場合は、`/shop/user_data/` のように、ディレクトリの部分を実際のパスに合わせてください。

:::message
**EC-CUBE2系では、ログインの送信先(`/frontparts/login_check.php`)にマネージドチャレンジをかけないでください。**
ヘッダーなどのログインフォームから、チャレンジをまだ通過していないお客様がいきなり POST すると、そのリクエストがチャレンジで止まり、ログインに失敗します(マイページの画面ではチャレンジを先に通過しているため、多くの場合は問題になりません)。ログインの総当たりは、後述のレート制限で守ります。
:::

![](/images/cloudflare-eccube/cloudflare-s.png =250x)

多くの場合は上記のバナーが一瞬表示されるのみで自動判定されるため、ショッピングの妨げになりません。
bot と疑わしい場合は、人間かどうかを判別するチェックボックスが表示されます。

:::message alert
**決済代行会社からの通知が止まらないかを確認してください。**
決済代行会社によっては、決済結果をショップのサーバーへ直接通知(結果通知プログラム、Webhook など)します。これはブラウザからのアクセスではないため、マネージドチャレンジを通過できません。
通知先の URL が `/shopping` などの配下にある場合は、そのパスを除外してください。
上の式の最後に、次の条件を追加します。

```
and not (http.request.uri.path eq "<通知先のパス>" and raw.http.request.uri.path eq "<通知先のパス>")
```

`http.request.uri.path` は URL 正規化をした後のパス、`raw.http.request.uri.path` は送られてきたままのパスです。正規化した後のパスだけで判定すると、`/x/..<通知先のパス>` のような別の書き方のパスまで除外されてしまうため、両方が一致したときだけ除外します。

決済代行会社からの通知は、ブラウザではないため、ブラウザ整合性チェック(Browser Integrity Check)でも止められることがあります。後述の「自社からのアクセスを除外する」と同じスキップのルールで、通知先のパス(上の `and not` を除いた、かっこの中の条件)を除外し、スキップする対象に **ブラウザ整合性チェック** も含めておくと安心です。

設定後は、テスト決済で受注のステータスが正しく更新されることを必ず確認しましょう。
:::

Cloudflare を導入すれば、無料で30秒もあれば設置できます。
今すぐ設定しましょう!

### (Freeプラン) EC-CUBE2系, 3系で2段階認証を実現する

EC-CUBE4.1より、管理画面で2段階認証の設定が可能となりました。
これをEC-CUBE2系、3系で実現する場合は独自カスタマイズが必要となり、多額のコストがかかります。
[Cloudflare Zero Trust](https://www.cloudflare.com/ja-jp/zero-trust/products/access/) を使用すれば、無料(50ユーザーまで)かつカスタマイズなしで2段階認証を実現できます。

1. Cloudflareにログインし、左のメニューから Zero Trust を選択します。
2. (初回のみ) チーム名を設定します。 `<チーム名>.cloudflareaccess.com` といったドメインが割り当てられますので、お好みのチーム名を設定します。
3. (初回のみ) プランを選択します。通常は Free プランで大丈夫です。
4. Settings → Authentication で、ログイン方法の **One-time PIN** が有効になっていることを確認します。
5. 左のメニューから Access controls → Applications を選択し、 **Create new application** ボタンをクリックします。
6. **Self-hosted and private** を選択します。
7. Add public hostname で、ご利用中のEC-CUBE管理画面の Subdomain、Domain、Path を設定します。
   ![](/images/cloudflare-eccube/zero_trust1.png)
8. ポリシーを以下のように設定します。
   ![](/images/cloudflare-eccube/zero_trust2.png)
   - Include > Selector > `Emails` でアクセス許可したいメールアドレスを設定します。 `Emails ending in` を選択すると、メールのドメイン名を設定できます。
   - Require > Selector > `Login Methods` で `One-time PIN` を選択します。
9. その他の設定は、特に指定がなければデフォルト値で問題ありません。保存します。

:::message alert
**管理画面に届くホスト名はすべて登録してください。**
`example.com/admin` だけを登録して `www.example.com/admin` を登録し忘れると、`www` 付きの URL から Zero Trust を迂回して管理画面を開けてしまいます。`www` 付きから `www` 無しへのリダイレクトを設定していても、多くの場合は GET リクエストにしか効かず、POST リクエストは素通りします。
1つのアプリケーションに複数のホスト名(public hostname)を追加できますので、ショップに届くホスト名をすべて列挙しましょう。
また、前述の Cloudflare Tunnel や秘密のヘッダーでオリジンへの直接アクセスを塞いでいないと、オリジンの IP アドレスから迂回されます。
:::

設定内容に問題がなければ、管理画面URLへアクセスした際に以下のような画面が表示されます。
![](/images/cloudflare-eccube/zero_trust3.png)

Email の欄に 8 で許可したメールアドレスを入力し、 `Send me a code` ボタンをクリックすると、ワンタイムパスワードが届きます。

![](/images/cloudflare-eccube/zero_trust4.png)

届いたワンタイムパスワードを入力し、 `Sign in` ボタンをクリックすると、EC-CUBE管理画面のログイン画面が表示されます。

Zero Trust では、ワンタイムパスワードの他、Microsoft 365、Google Workspace などのSSO(シングルサインオン)も可能です。
Cloudflare アカウントのメンバーには、ログイン方法の `Cloudflare` を有効にすると、Cloudflare のログインでそのまま通過させることもできます。
複数のログイン方法を使う場合は、Include に各ログイン方法を並べ、Require に許可するメールアドレス(のドメイン)を設定すると、「どの方法でログインしても、許可したメールアドレスの人だけが通過できる」ポリシーになります。

![](/images/cloudflare-eccube/zero_trust5.png)

これらの認証プロバイダと連携することで、生体認証などの多要素認証も実現可能です。
事務所の IP アドレスを Bypass(素通り)させるポリシーを追加することも可能ですので、運用に合わせて柔軟に管理画面を保護することができます。

EC-CUBE4.1系以降をお使いの方も、Zero Trust を組み合わせることで、より堅牢に管理画面を保護することができます。
もちろん、WordPress など他のCMSの管理画面も同様の方法で保護することが可能です。
.htaccess によるベーシック認証や、EC-CUBE管理画面機能のIP制限よりも、無料でより柔軟かつ安全に保護できますので、今すぐ設定しましょう!

### (Freeプラン) 不正注文から護る

不正に入手したクレジットカード番号を使用して高額商品を購入される、不正注文に悩まれている店舗も多いと思います。
3Dセキュア2.0を導入することで、チャージバック保証を受けることができますが、未然に防ぐことができれば、それに越したことはないですよね。

経験上、不正注文の多くは AWS などのクラウドを利用しています。
AWS から購入フローなどへのアクセスにマネージドチャレンジを設定することによって、不正注文を未然に防ぐことが可能です。

セキュリティ → セキュリティルールの **ルールを作成 → カスタムルール** で、以下のルールを作成します。
「式を編集」から、次の式を直接入力すると簡単です。

```
(ip.geoip.asnum in {16509 14618})
and (
  (http.request.uri.path contains "/shopping/" or ends_with(http.request.uri.path, "/shopping"))
  or (http.request.uri.path contains "/mypage/" or ends_with(http.request.uri.path, "/mypage"))
  or (http.request.uri.path contains "/entry/" or ends_with(http.request.uri.path, "/entry"))
  or (http.request.uri.path contains "/forgot/" or ends_with(http.request.uri.path, "/forgot"))
  or (http.request.uri.path contains "/contact/" or ends_with(http.request.uri.path, "/contact"))
  or (http.request.uri.path contains "/products/review")
  or (http.request.uri.path contains "/product_review/")
)
and not (
  (starts_with(http.request.uri.path, "/user_data/") or starts_with(http.request.uri.path, "/upload/") or starts_with(http.request.uri.path, "/html/"))
  and http.request.uri.path.extension in {"gif" "jpg" "jpeg" "png" "webp" "avif" "svg" "ico" "css" "js" "map" "woff" "woff2" "ttf" "pdf"}
  and not http.request.uri.path contains ".php"
)
and not cf.client.bot
```

![](/images/cloudflare-eccube/aws_block1.png)
*画像は2023年当時の旧ルールです。現在は上記の式をおすすめします。*

- ルール名: AWS マネージドチャレンジ (など任意のルール名)
- 受信要求が一致する場合
  | 条件 | 内容 |
  |------|------|
  | AS Num | `16509` または `14618` (AWS) |
  | URIパス | 前述のマネージドチャレンジと同じ(購入・マイページ・会員登録・パスワード再発行・お問い合わせ・商品レビュー) |
  | 既知のボット (Known Bots) | 等しくない (false) |
- アクションを選択する: マネージドチャレンジ

**AS Num** は、AWSのIPアドレス範囲を表す番号です。AWS は `16509` (AMAZON-02) のほかに `14618` (AMAZON-AES) も使っています。

AWS からのすべてのアクセスを対象にせず、購入・会員登録・お問い合わせ・パスワード再発行などのパスに絞り、検証済みのボットを除外しているのは、次の理由からです。

- **AI 検索や AI エージェントを止めてしまう。** ChatGPT などの AI 検索のクローラーや、ユーザーの代わりにサイトを閲覧する AI エージェントの多くはクラウド上で動いています。AWS を一律に止めると、商品ページが AI 検索に載らなかったり、AI エージェント経由のお客様が商品を見られなかったりします。
- **スーパーボットファイトモードの「検証済みのボット: 許可」では救えない。** カスタムルールはスーパーボットファイトモードよりも**先に**評価されます。Amazonbot など AWS 上で動く検証済みのボットも、このルールに先に引っかかってしまいます。そのため、`not cf.client.bot`(既知のボットではない)でルール自体から除外しています。
- **不正注文の入口は購入フローなど一部のパスに限られる。** 商品ページを見られるだけなら被害はありません。守るべきパスに絞っても効果はほとんど変わりません。

2026年7月から、Web Bot Auth という仕組みで電子署名した AI エージェント(Signed agents)も「検証済み」として扱われるようになっています。今後 AI エージェント経由の購入(エージェンティックコマース)が増えていくことを考えても、正当な bot を区別できるルールにしておくのがおすすめです。

購入フローなどに限定しているので、Let's Encrypt の証明書更新(`/.well-known/acme-challenge`)を除外する条件も不要です。

不正注文のほとんどは自動化された bot ですので、マネージドチャレンジで防ぐことができます。
しかし、人間による不正注文で、マネージドチャレンジを通過してしまう場合もあります。
マネージドチャレンジを通過してしまう不正注文が多い場合は、アクションをブロックに設定して様子を見ましょう。
なお、前述の決済代行会社からの通知が AWS から届く場合もあります。通知先のパスが上記に含まれる場合は除外してください。

### (Freeプラン) AI クローラー/エージェントの扱いを決める

2026年7月から、すべてのプランで AI からのアクセスを次の3つの用途に分けて、許可・ブロックを設定できるようになりました。

| 用途 | 内容 |
|------|------|
| Search (検索) | AI 検索の結果に表示するためのクロール |
| Agent (エージェント) | ユーザーの代わりにサイトを閲覧・操作する AI エージェント |
| Training (学習) | AI モデルの学習データにするためのクロール |

設定は セキュリティ → 設定 で **Bot traffic** に絞り込んで行います。
用途ごとに「すべてのページでブロック」「広告を表示するページだけブロック」「ブロックしない」を選べます。

**2026年9月15日以降に Cloudflare に追加したドメインでは、Training と Agent を広告のあるページでブロックするのが既定になっています。**
それ以前から使っているドメインでも、意図した設定になっているか一度確認しておきましょう。

EC サイトでのおすすめは次のとおりです。

- **Search と Agent は許可する。** AI 検索で商品が紹介されたり、AI エージェントが商品を探したりすることは、集客につながります。購入フローなどは、前述のマネージドチャレンジやレート制限で守ります。
- **Training をブロックする場合は SEO への影響に注意する。** Cloudflare の changelog によると、Training をブロックすると、検索と学習を兼ねるクローラー(Googlebot・Applebot・Bingbot など)にも影響します。商品ページの検索順位に影響しないか、確認してから設定しましょう。

あわせて、Cloudflare が管理する robots.txt を有効にすると、AI の学習用クローラーにクロールを控えるよう伝える記述を Cloudflare が自動で追加してくれます。

### (Pro/Freeプラン) EC-CUBE2系, 3系でスロットリング/アカウントロックを実現する

EC-CUBE4.2.1から、EC-CUBE本体にスロットリング機能が実装されました。
ログインに何回か失敗すると、一定期間ログインができなくなる仕組みです。
こちらもEC-CUBE2系、3系で実現しようと思うと独自カスタマイズが必要になるのですが、Cloudflare の **レート制限ルール** を使用することで実現可能です。

セキュリティ → セキュリティルールの **ルールを作成 → レート制限ルール** で、以下のルールを作成します。
「式を編集」から、次の式を入力します。

```
(
  (http.request.uri.path contains "/shopping/" or ends_with(http.request.uri.path, "/shopping"))
  or (http.request.uri.path contains "/mypage/" or ends_with(http.request.uri.path, "/mypage"))
  or (http.request.uri.path contains "/entry/" or ends_with(http.request.uri.path, "/entry"))
  or (http.request.uri.path contains "/forgot/" or ends_with(http.request.uri.path, "/forgot"))
  or (http.request.uri.path contains "/contact/" or ends_with(http.request.uri.path, "/contact"))
  or (http.request.uri.path contains "/login_check")
)
and not (
  (starts_with(http.request.uri.path, "/user_data/") or starts_with(http.request.uri.path, "/upload/") or starts_with(http.request.uri.path, "/html/"))
  and http.request.uri.path.extension in {"gif" "jpg" "jpeg" "png" "webp" "avif" "svg" "ico" "css" "js" "map" "woff" "woff2" "ttf" "pdf"}
  and not http.request.uri.path contains ".php"
)
```

![](/images/cloudflare-eccube/rate_limit1.png)
*画像は2023年当時の設定です。現在は以下の設定をおすすめします。*

- ルール名: ログイン (など任意のルール名)
- 同じ特性を持つ場合: IP
- レートが次の値を超えた場合
  | リクエスト | 期間 |
  |------------|------|
  | 30         | 1分  |
- 次に、アクションを実行します: マネージドチャレンジ

同じ IP アドレスから購入フロー・マイページ・会員登録・パスワード再発行・お問い合わせ・ログインへのリクエストが、1分間に30回を超えたらマネージドチャレンジをかける設定です。

ログインの送信先は、EC-CUBE の版で次のように違います。**ログインの総当たりはこのレート制限で守る** ので、送信先が必ず対象に含まれるようにしてください。

| 版 | ログインの送信先 | 対象にする条件 |
|---|---|---|
| EC-CUBE2系 | `/frontparts/login_check.php` (マイページ・ヘッダーなどのログインフォーム)、`/shopping/index.php` (購入画面のログイン。`mode=login`) | `/login_check`、`/shopping/` |
| EC-CUBE3系 | `/login_check` (マイページ・購入画面のログインとも) | `/login_check` |
| EC-CUBE4系 | `/mypage/login` (マイページ・購入画面のログインとも) | `/mypage/` |

EC-CUBE2系の `/frontparts/login_check.php` には、前述のとおり常時のマネージドチャレンジをかけられません。

アクションをブロックにしないのは、**通常のお客様の購入が止まる** ためです。
購入フローは、お届け先 → お支払い方法 → 確認 → 完了と短時間に何度もリクエストし、決済モジュールの画面の部品(Ajax)の読み込みも `/shopping` 配下にあります。「10秒間に5回を超えたら1時間ブロック」のように厳しくすると、お客様が1時間購入できなくなります。
マネージドチャレンジなら、通常のお客様はブラウザがチャレンジを自動で解いて先に進めますが、総当たりのような自動化されたアクセスは止まります。

#### Freeプランの場合

Freeプランでもレート制限ルールを1つ作れますが、期間は10秒、アクションはブロック、ブロックする期間は10秒に限られます。
購入フローまで対象にすると通常のお客様を止めやすいので、**ログインとパスワード再発行だけ** に絞ります。

```
(http.request.uri.path contains "/login_check")
or (http.request.uri.path contains "/mypage/login")
or (http.request.uri.path contains "/shopping/index")
or ends_with(http.request.uri.path, "/shopping/")
or (http.request.uri.path contains "/forgot")
```

`/shopping/index` と `/shopping/` は、EC-CUBE2系の購入画面のログイン(`mode=login`)のためです。購入画面の入口なので通常の購入でも数えられますが、通常のお客様が10秒間に5回を超えて開くことはまずありません。EC-CUBE3系/4系では、この2行は不要です。
`/shopping/index.php` を「で終わる」(`ends_with`)で指定しないのは、`/shopping/index.php/x` のように後ろに文字を足しても同じスクリプトが動き、すり抜けられるためです。

- 同じ特性を持つ場合: IP
- レートが次の値を超えた場合: 10秒間に5リクエスト
- 次に、アクションを実行します: ブロック (期間 10秒)

ブロックが10秒で解けても、総当たりの速度を大きく落とせます。

### (Proプラン) 悪質な bot から護る

Cloudflare のProプランには **[スーパーボットファイトモード](https://developers.cloudflare.com/bots/get-started/super-bot-fight-mode/)** という機能があります。
これは、Cloudflare がGoogleのような安全な検索クローラーか、悪質な bot かを自動判別してくれるオプションです。

セキュリティ → 設定 で **Bot traffic** に絞り込み、**スーパーボットファイトモード** を有効にします。
以下のような設定がおすすめです。

- 明らかに自動化によるもの(Definitely automated): マネージドチャレンジ
- 検証済みのボット(Verified bots): 許可
- 静的リソースの保護(Static resource protection): OFF
- WordPress 向けに最適化する(Optimize for WordPress): WordPress を併用している場合は ON
- JavaScript 検出(JavaScript detections): ON

JavaScript 検出は、ブラウザで軽量な JavaScript を実行して bot かどうかの判定精度を上げる機能です。

Cloudflare のドキュメントには「Cloudflare Tunnel を使う場合は Definitely automated を許可のままに」という注意があります。これは `cloudflared access` など、ブラウザ以外のクライアントで Zero Trust のアプリケーションに接続する場合のものです。この記事のように Tunnel で Web サイトを公開するだけなら、マネージドチャレンジで問題なく運用できています。`cloudflared access` などを同じゾーンで使う場合は、許可にしてください。

なお、前述のとおりカスタムルールはスーパーボットファイトモードより先に評価されます。
外形監視サービスなど、止めたくない自動アクセスがある場合は、カスタムルールの **スキップ** アクションで、スーパーボットファイトモードを対象外にします(後述の「自社からのアクセスを除外する」も参照)。

### (Proプラン) 日々繰り返される不正アクセスから護る

Cloudflare のProプランの管理ルールには、強力な WAF ルールが付属しています。
Freeプランでは、特に深刻な脆弱性に対するルールしかありませんが、Proプランではより高度なルールセットが利用できます。

セキュリティ → 設定 で **Web application exploits** に絞り込み、**Cloudflare 管理ルールセット** をONに設定します。

これで多くの脆弱性攻撃を防ぐことができます。

同じ画面にある **Cloudflare OWASP コア ルールセット** は、OFF のままにすることをおすすめします。
Cloudflare のドキュメントで、OWASP コア ルールセットは **誤検知が多く、Cloudflare 管理ルールセットに重ねても効果はわずか** と注意されています([Get started](https://developers.cloudflare.com/waf/get-started/))。

- 既定の設定(パラノイアレベル PL1、しきい値 Medium - 40)では、攻撃の多くは Cloudflare 管理ルールセットが先に止めるため、ほとんど発動しません。
- 感度を上げる(PL2、しきい値 High - 25 など)と、商品画像やトップページへの通常のアクセスや、**管理画面での保存の操作(POST)にまでチャレンジがかかる** ことがあります。

使う場合は、セキュリティイベントで誤検知を確認しながら調整してください。

#### 漏洩した資格情報の検出

管理ルールセットの「Cloudflare の漏洩した資格情報のチェック」(Exposed Credentials Check)は非推奨になり、後継の **[漏洩した資格情報の検出](https://developers.cloudflare.com/waf/detections/leaked-credentials/)(Leaked credentials detection)** に置き換わりました。
ログインフォームに送信されたメールアドレス・パスワードが、過去に漏洩したものと一致するかを Cloudflare が判定してくれます。
他のサイトから漏洩した ID/パスワードを使ってログインを試みる **リスト型攻撃(クレデンシャルスタッフィング)** に有効です。

1. セキュリティ → 設定 で **Detection tools** に絞り込み、**漏洩した資格情報の検出** をONにします。
2. セキュリティ → セキュリティルールの **ルールを作成 → カスタムルール** で、次の式のルールを作成し、アクションをマネージドチャレンジにします(Proプラン以上)。
   ```
   (cf.waf.credential_check.username_and_password_leaked)
   ```
3. 管理ルールに「Cloudflare の漏洩した資格情報のチェック」(Exposed Credentials Check)が残っていれば、OFF にします。両方を有効にすると、ログインまわりのリクエストの遅延が増えます。

Cloudflare のドキュメントでは「Freeプランでは既定で有効」とされていますが、無効になっていることがあります。ダッシュボードで実際の状態を確認してください。

:::message alert
**EC-CUBE のログインフォームは、自動では検出されません。**
Cloudflare が自動で検出するのは、WordPress などの一般的なログインフォームです。EC-CUBE2系の会員ログイン(`/frontparts/login_check.php`)への送信は、検査の対象になりません(EC-CUBE3系/4系も同様と考えられます)。検出する場所を自分で指定できるのは Enterprise プランのみです。

そのため、**EC-CUBE の会員ログインは、この機能ではなく前述のレート制限で守ってください。** この機能は、WordPress を併用している場合のログインや、一般的なログイン画面を狙ったリスト型攻撃の検知に役立ちます(実際に、存在しないログイン画面に漏洩したパスワードで送信してくる攻撃を検出していました)。
:::

#### 管理画面も WAF の対象にする

前出のスーパーボットファイトモードもそうなのですが、重要なのは **管理画面側もWAFの対象とする** ことです。
EC-CUBEにおけるクレジットカード漏洩事故の多くは、管理画面側の機能を攻撃してファイルを改竄します。
[2021年に発生した深刻な脆弱性](https://www.ec-cube.net/info/weakness/weakness.php?id=77)も、管理画面にWAFを設定していればブロックすることができました。
最近は、管理画面URLを変更したり、IP制限をかけても、それを乗り越えて攻撃されますからね。**WAFは重要**です。

### (Freeプラン) 攻撃に使われるパスと、なりすましサイトの中継を塞ぐ

2026年12月時点で、EC-CUBE3系/4系の `/_fragment` を狙ったスキャンが増えています。

`/_fragment` は、EC-CUBE3系/4系が使っているフレームワーク(3系は Silex、4系は Symfony)の内部用のパスです。`index_dev.php` は、EC-CUBE3系に含まれる開発用のフロントコントローラーです。
どちらも通常の運用で外部から使うことはなく、悪用されると危険なパスです。Cloudflare でブロックしておくことをおすすめします。
この節で紹介する `\` を含むパスとなりすましサイトのブロックは、EC-CUBE2系にも有効です。EC-CUBE2系でも同じルールをそのまま使えます。

セキュリティ → セキュリティルールの **ルールを作成 → カスタムルール** で、「式を編集」から次の式を入力します。

```
(lower(http.request.uri.path) contains "/_fragment")
or (lower(http.request.uri.path) contains "/index_dev")
or (raw.http.request.uri.path contains "\\")
```

- ルール名: 攻撃に使われるパスをブロック (など任意のルール名)
- アクションを選択する: ブロック

`/index.php/_fragment` のようにフロントコントローラーを経由した形や、EC-CUBE をサブディレクトリ(`/shop/_fragment` など)に置いている場合でも届くので、「等しい」ではなく「含む」で指定します。
`index_dev.php` の拡張子を省いているのは、Apache の `MultiViews` が有効なサーバーでは、`/index_dev` でも `index_dev.php` が動くためです。

最後の行は、`\` (バックスラッシュ)を含むパスのブロックです。URL 正規化は `\` を `/` に変えますが、Linux の Apache は `\` をただの文字として扱います。この違いを使うと、Cloudflare には別のパスに見せかけて、ルールをすり抜けられるおそれがあります。ブラウザは `\` を `/` に変えて送るので、通常のアクセスには影響しません。

このルールは、Cloudflare の **URL 正規化(Normalize incoming URLs)** が有効であることを前提にしています。
正規化が無効だと、`/%5Ffragment` のようにエンコードしたパスはルールに一致しません。しかし、Apache はデコードしてから処理するため、EC-CUBE には届いてしまいます。
ダッシュボードの **ルール** のメニューにある URL 正規化の設定で、「受信 URL を正規化」が有効になっていること、正規化の種類が「Cloudflare」になっていることを確認してください。「受信 URL を正規化」は既定で有効ですが、正規化の種類の既定は「RFC 3986」なので、ゾーンによっては変更が必要です。
「Cloudflare」の種類では、`//` を `/` にまとめ、`\` を `/` に変えてから正規化します。もう一方の「RFC 3986」では `//` がまとめられないため、「で始まる」や「等しい」で指定したルールは、`//shopping/` のようにスラッシュを重ねた URL ですり抜けられます。
正規化を無効から有効にする場合や、正規化の種類を変える場合は、既存のルールの照合結果が変わることがあります。`//` や `../`、`\` を含むパスを条件にしたルールがないかを先に確認してから、変更しましょう。

設定後、`https://<ショップのドメイン>/_fragment` と `https://<ショップのドメイン>/%5Ffragment` にアクセスして、どちらも Cloudflare のブロック画面(403)が表示されることを確認してください。

:::message
**ブロックのルールは、スキップのルールより上に置いてください。**
次の「自社からのアクセスを除外する」のスキップのルールは、それより下にあるカスタムルールをすべて飛ばします。ブロックのルールがスキップより下にあると、スキップの対象からのアクセスは素通りしてしまいます。
:::

WordPress を併用している場合は、同じブロックのルールに `or (lower(http.request.uri.path) contains "/xmlrpc")` も加えておくと、XML-RPC を使った総当たりや大量のリクエストを止められます(XML-RPC を使う連携をしていない場合)。

#### なりすましサイトからの中継を塞ぐ

ショップとよく似たドメインを取得し、Cloudflare Workers を使って **本物のショップを丸ごと中継する** なりすましサイトの手口があります。
商品も画像も本物と同じように表示されるため、お客様が見分けるのは困難です。

他のドメインの Worker からのアクセスは、上のブロックのルールに次の条件を足すと止められます。`example.com` は、Cloudflare に登録しているショップのドメイン(ゾーン名。`www` は付けない)に置き換えてください。

```
or (not cf.worker.upstream_zone in {"" "example.com"})
```

`cf.worker.upstream_zone` は、Worker からのアクセスのときに、その Worker が動いているドメインが入る項目です。Worker を経由しない通常のアクセスでは空(`""`)になるため、お客様のアクセスには影響しません([Cloudflare のドキュメント](https://developers.cloudflare.com/waf/custom-rules/use-cases/block-worker-subrequests/))。
なりすましサイトのドメインを指定してブロックする方法では、ドメインを替えられると効かなくなるため、「自分のドメイン以外をすべて止める」形にしています。

自社の別のドメインで動かしている Worker や、Workers を使う外部サービスからショップにアクセスさせている場合は、そのドメインも `{}` の中に加えてください。
なお、この方法で止められるのは Cloudflare Workers を使った中継だけです。

### (Freeプラン) 自社からのアクセスを除外する

ここまでの設定で、自社の事務所から管理画面で大量の操作をしたときなどに、レート制限やボット判定に引っかかってしまうことがあります。
また、EC-CUBE の管理画面では、商品説明やページの編集で HTML タグや JavaScript を含む内容を保存します。これが攻撃のように見えるため、管理ルールにブロックされることがあります。
その場合は、事務所の IP アドレスからのアクセスを除外するルールを作成します。

セキュリティ → セキュリティルールの **ルールを作成 → カスタムルール** で、以下のルールを作成します。

- ルール名: office (など任意のルール名)
- 受信要求が一致する場合
  | フィールド        | オペレーター | 値                     |
  |-------------------|--------------|------------------------|
  | IP ソースアドレス | 等しい       | (事務所の IP アドレス) |
- アクションを選択する: スキップ
  - スキップする WAF コンポーネント: 残りのカスタムルール、すべてのレート制限ルール、すべての管理ルール、スーパーボットファイトモード(Proプラン以上)、ブラウザ整合性チェック

カスタムルールは上から順に評価されますので、このルールは**一覧の一番上**に移動してください。
ただし、前述の `/_fragment` のように、自社からのアクセスでも止めてよいブロックのルールは、このルールより上に置きます。

:::message
**Freeプランのボットファイトモードはスキップできません。**
スキップの対象にできるのは、Proプラン以上のスーパーボットファイトモードです。Freeプランのボットファイトモードで事務所や監視サービスのアクセスが止められてしまう場合は、ボットファイトモードを OFF にするか、Proプランへの変更を検討してください。
:::

外形監視サービスや Application Insights の可用性テストなど、止めたくない自動アクセスも同じようにスキップできます。
ただし、スキップは保護を外す設定です。次の点に注意して、条件はできるだけ狭くしましょう。

- **ユーザーエージェントだけを条件にしない。** ユーザーエージェントは攻撃者がいくらでも偽装できます。監視サービスのユーザーエージェントを名乗るだけで、WAF やレート制限を素通りされてしまいます。
- **送信元の IP アドレスと組み合わせる。** 外形監視サービスの多くは、監視に使う IP アドレスを公開しています。ユーザーエージェントと IP アドレスの両方が一致したときだけスキップしましょう。
- **外形監視サービスは、IP アドレスで絞れてもボット判定だけをスキップする。** 監視に使う IP アドレスとユーザーエージェントは、多くの場合そのサービスの全利用者で共通です。攻撃者も同じサービスに登録すれば、あなたのショップの URL を監視先に設定してリクエストを送れます。スキップするのはスーパーボットファイトモードとブラウザ整合性チェックだけにして、カスタムルール・レート制限・管理ルールはスキップしないようにします。この設定では、`/shopping/` などの守っているパスを監視するとチャレンジで止まり、障害と誤って通知されます。監視先は、トップページや商品一覧など、チャレンジの対象にしていないページにしましょう。
- **決済代行会社からの通知は、パスを完全一致で指定する。** 「含む」で指定すると、同じ文字列を含む別のパスまで除外されます。前述のとおり、`http.request.uri.path` と `raw.http.request.uri.path` の両方を `eq` で指定しましょう。

:::message
**値の前後に空白が紛れ込んでいないか確認してください。**
ダッシュボードで値をコピー&ペーストすると、`" /user_data/xxx.php"` のように先頭に空白が入ることがあります。この条件は二度と一致しないため、除外もブロックも効きません。
先頭に空白の入った条件が、何年も効かないまま残っていることは珍しくありません。「式を編集」で式を表示して確認しておきましょう。
:::

### Claude Code や Codex に設定を任せる

ここまでの設定は、すべてダッシュボードから手作業でできますが、ショップが複数あったり、設定を見直したりするときには手間がかかります。
Cloudflare の設定は **API や Terraform で操作できる** ので、[Claude Code](https://claude.com/claude-code) や [Codex](https://openai.com/codex/) のような AI コーディングエージェントに依頼して設定することも可能です。

たとえば、次のような依頼ができます。

- 「この記事の設定を、example.com のゾーンに Terraform で反映して」
- 「今のゾーンの WAF のルールを一覧にして、この記事の推奨設定と違うところを教えて」
- 「既存のダッシュボードの設定を cf-terraforming で Terraform のコードに取り込んで」

Cloudflare の設定(DNS、Tunnel、Zero Trust、WAF のルール)を Terraform で管理しておけば、変更も Claude Code に依頼できます。
設定をコードで管理すると、変更の差分をレビューできるうえ、ダッシュボードでの意図しない変更にも気づけます。

#### API トークンは直接渡さない

Cloudflare の API トークンは、**チャットに貼り付けたり、ファイルに直接書いたりしてはいけません。** 会話の履歴やファイルに残り、漏洩の原因になります。
次のような安全な方法で渡しましょう。

- **API トークンの権限は最小限にする。** 「すべてのゾーン」ではなく対象のゾーンだけに絞り、必要な権限(DNS、WAF、Zero Trust など)だけを付けたトークンを作成します。
- **トークンはパスワードマネージャーに保存し、実行時にだけ読み込む。** たとえば [1Password CLI](https://developer.1password.com/docs/cli/) (`op` コマンド)を使うと、ファイルには `op://` で始まる参照だけを書き、コマンドの実行時にだけトークンを環境変数に注入できます。

```bash:.env.tpl
# 値そのものではなく、1Password の参照だけを書く (Git にコミットしても安全)
CLOUDFLARE_API_TOKEN=op://<vault>/<item>/credential
```

```bash
# 実行時だけトークンを注入する。ディスクには復号した値が残らない
op run --env-file=.env.tpl -- terraform plan
```

Claude Code や Codex に依頼するときも「API トークンは `op run --env-file=.env.tpl` 経由で渡して」と伝えておけば、トークンの値そのものを AI エージェントに見せずに作業を進められます。
`CLAUDE.md` (Codex なら `AGENTS.md`) にこのルールを書いておくのもおすすめです。

また、本番のショップに反映する前に **`terraform plan` の結果を人間が確認し、承認してから `apply` する** 運用にしましょう。
設定を誤ると、正常なお客様のアクセスまで止めてしまう可能性があります。

#### Cloudflare 公式の MCP サーバーを使う (ChatGPT からも利用可能)

Cloudflare は、AI エージェントから Cloudflare を操作するための [公式の MCP サーバー](https://developers.cloudflare.com/agents/model-context-protocol/cloudflare/servers-for-cloudflare/)(`https://mcp.cloudflare.com/mcp`)を提供しています。
DNS・WAF・Zero Trust など、2,500 以上の Cloudflare API を自然言語で扱えます。
Terraform を用意しなくても「この記事の推奨設定と今の設定を比べて」といった依頼ができます。

| クライアント | 導入方法 |
|--------------|----------|
| Claude Code | `/plugin marketplace add cloudflare/skills` → `/plugin install cloudflare@cloudflare` ([手順](https://developers.cloudflare.com/agent-setup/claude-code/)) |
| Codex | `codex mcp add cloudflare --url https://mcp.cloudflare.com/mcp` ([手順](https://developers.cloudflare.com/agent-setup/codex/)) |
| ChatGPT | プラグイン → + → カスタム MCP サーバーを追加 で上記 URL を登録(書き込みまで使えるのは Business / Enterprise / Edu プラン。Pro プランは読み取りのみ) |

初めて接続するときに Cloudflare の認可画面が表示され、AI に与える権限(スコープ)を選べます。

![](/images/cloudflare-eccube/mcp_oauth_scopes.png)
*ChatGPT(Business プラン)から接続したときの認可画面*

- **Minimal**: 最小限の権限
- **Read only**: 設定の読み取りのみ
- **Full access**: 設定の変更を含むすべての権限

**普段は Read only で接続するのがおすすめです。** 設定の確認や、推奨設定との比較であれば読み取りだけで十分です。
Advanced から権限をさらに細かく絞ることもでき、対応しているクライアントでは、必要になったときに追加の権限を求められます。

:::message alert
**MCP 経由の変更は、その場で本番に反映されます。**
Terraform の `plan` のように、反映前に差分を確認する仕組みはありません。会話の中で AI が判断した変更が、そのままショップに適用されます。
**調査や確認は MCP(Read only)で、本番の変更は Terraform で差分を確認してから** という使い分けをおすすめします。
MCP で変更する場合も、書き込みの前に必ず確認を求める設定にしておきましょう。
:::

## Cloudflare と併せて推奨する措置: SSH/FTP ユーザーと Web サーバーの権限を分離する

前述のとおり、EC-CUBE のクレジットカード漏洩事故の多くは、ファイルを改竄して決済画面にカード情報を盗み取るコードを仕込む手口です。
Cloudflare は攻撃をサーバーに届きにくくしますが、すべての攻撃を止められるわけではありません。
**万一、攻撃がサーバーに届いても、ファイルを改竄できないようにしておく** ことが最後の砦になります。

### 改竄「検知」より改竄「防止」が重要

EC サイトで改竄事故が起きると、次のような大きな打撃を受けます。

1. **決済代行会社によりクレジットカード決済が停止されます。** カード情報の漏洩の疑いがある以上、安全が確認できるまで再開できません。
2. **フォレンジック調査(専門の調査会社による原因と被害範囲の調査)を受ける必要があります。** 費用は数十万〜数百万円かかります。
3. **調査が終わるまでカード決済を再開できません。** その間の売上の多くが失われ、お客様からの信用も損ないます。

改竄検知のツールは「改竄されたこと」に早く気づくためのものです。検知した時点で、すでに事故は起きています。
早く気づけば被害の拡大は抑えられますが、決済の停止やフォレンジック調査は避けられません。
**最初から改竄できない状態にしておく「改竄防止」の方が、はるかに重要** です。

### 改竄防止の基本: ファイルの所有者を分ける

改竄を防ぐには、ファイルのパーミッションを次のように分けるのが理想です。

| 所有者 | 対象 | Web サーバー(Apache など)からは |
|--------|------|-----------------------------------|
| SSH/FTP ユーザー | プログラム、テンプレート、プラグイン、設定ファイルなど | 読み取りのみ |
| Web サーバー | 商品画像のアップロード先、キャッシュ、ログ、セッションなど | 書き込み可 |

こうしておけば、脆弱性を突かれて Web サーバーの権限でコードを実行されても、プログラムやテンプレートは書き換えられません。

### これまでの問題: 管理画面の機能が動かなくなる

ところが EC-CUBE は、管理画面からの操作でプログラムやテンプレートのファイルを書き換える作りになっています。
デザイン管理(ページ・ブロック・CSS の編集)、コンテンツ管理(ファイル管理)、プラグインのインストール・更新などです。
そのため、[公式ドキュメントのパーミッション設定](https://doc4.ec-cube.net/permission) に沿って書き込み権限を厳しくすると、これらの機能が動かなくなります。
EC-CUBE4系には、ファイルを書き込む機能を無効にする `ECCUBE_RESTRICT_FILE_UPLOAD` という設定もありますが、無効にした機能の代わりの手段がないため、実際の運用では選びにくいのが現状です。

### 解決策: 書き込みを CLI に移す (開発中)

そこで、**管理画面で行っていた書き込みを、SSH ユーザーの権限で実行する CLI(コマンドライン)に移す** 開発を進めています。
Web サーバーにはアップロード先やキャッシュなど最小限の書き込み権限だけを与え、コンテンツ管理・デザイン管理・プラグイン管理は SSH でログインして CLI から行います。
FTP/SSH のパスワードを管理画面に入力させる方式と違い、Web アプリケーションに認証情報を一切渡さずに済むのも利点です。

- **EC-CUBE4系**: [EC-CUBE/ec-cube#7072](https://github.com/EC-CUBE/ec-cube/issues/7072) で、EC-CUBE 4.4 に向けて設計・実装を進めています。
  - ページ・ブロック・メールテンプレート(`eccube:page:apply` など)、CSS/JS、`html/user_data` のファイル、`.env`、署名鍵などを CLI から操作できるようにします。
  - ページやブロックは「DB のレコード」と「テンプレートファイル」の組で管理されているため、ファイルを `scp` や `git pull` で配るだけでは反映されません。CLI はこの2つを一緒に更新します。
  - プラグインの管理は、既存の `eccube:plugin:*` コマンドで行えます。
- **EC-CUBE2系**: [ec-cube2/cli](https://github.com/ec-cube2/cli) (`composer require ec-cube2/cli`) で対応を進めています。
  - プラグインやモジュールの管理(`plugin:*`、`module:*`)、オーナーズストアからのダウンロード(`ownersstore:download`)はすでに CLI から行えます。Web サーバーにソースコードへの書き込み権限がない環境で、決済モジュールを更新できることも確認しています。
  - CLI が作るファイルのパーミッションを `UMASK` で指定できます。
  - 残りのコンテンツ管理・デザイン管理の操作は [ec-cube2/cli#19](https://github.com/ec-cube2/cli/issues/19) で開発中です。

どちらも、同じ内容を何度実行しても結果が変わらない(`apply`)、標準入力から内容を渡せる、`--dry-run` で差分を確認できる、`--format=json` で結果を返す、といった設計にしています。
デプロイの仕組みや CI、Claude Code や Codex のような AI エージェントからも扱いやすくなりますので、前述の「Claude Code や Codex に設定を任せる」と組み合わせて、コンテンツの更新まで安全に自動化できるようになります。

:::message
いずれも2026年12月時点で開発中の内容を含みます。仕様は今後変更される可能性があります。
:::

## まとめ

ご紹介した設定をすることで、EC-CUBE2系、3系でも4系と遜色ないセキュリティ対策が可能です。
4系をお使いの方も Cloudflare を利用することで、日々繰り返される攻撃から護ることができます。
特に WordPress を併用されているショップは、WordPress 経由での攻撃が多発していますので、ぜひ Cloudflare の導入をおすすめします。

そして、どの設定も **Cloudflare を迂回されたら効きません。** Cloudflare Tunnel (共有レンタルサーバーでは秘密のヘッダー)でオリジンへの直接アクセスを塞ぐところから始めましょう。
さらに、SSH/FTP ユーザーと Web サーバーの権限を分離しておけば、万一攻撃がサーバーに届いてもファイルの改竄を防げます。
AI 検索や AI エージェント経由のお客様も増えていきます。悪質な bot は止めつつ、正当な bot は通す設定を心がけましょう。
