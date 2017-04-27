# 目的
**サーバーを素早く実装し、素早く完成させること**<br>
ではなく、
## サーバー実装を通して、完成させるための「気づき」を得ること

> 「描き方を教えるのは簡単だ。でも、大事なのは自分で気づくことだ。教えられることに慣れた人間は、自分だけの力で同じことができなくなっていく。気づく目を持つには、対象物と徹底的に向き合う時間が必要なんだ」

(参考: １２時間円柱を描きつづけてはじめてわかったこと。「気づく」までにはたくさんの時間がかかるのに、みんな先に教わってしまうんだね。
http://izoomi-momo.jugem.jp/?eid=1243701)

<br>

# ルール
### 【超重要】 サーバー実装は業務なので、業務時間内（10:00-17:30）で実装してください

## サーバー実装の心構え
### その1. 1次情報に当たるべし！！
Qiita、StackOverflowなど第三者によって提供されている情報は原則閲覧禁止<br>
下記「参考資料」の公式のドキュメントを読んでみよう
### その2. 己の力でドキュメントを読み解くべし！！
自力でドキュメントを読み解く力を身につけて、エンジニアとしての限界値を伸ばすための素養を身につける<br>
ただし、30分考えたり、調べたりしても全く進捗がないような場合は、サーバー講師に質問しよう！
### その3. とりあえず動くコードを書くべし！！
Java的に正しいコードを書くのは大事だが、まずは動くコードを！

<br>

# サーバー実装手順
## 実装者の事前準備
1. kensyu2017リポジトリで「http」ブランチにチェックアウトする
2. 「http」ブランチから「{自分の名前}_http」ブランチをチェックアウトする
    - 例: yamamoto_http
    - ※ 基本的に実装者が触ることになるブランチは「{自分の名前}_http」ブランチのみ
## 各STEPの実装手順
1. 「{自分の名前}_http」ブランチから各ステップのブランチ「{自分の名前}_http{STEP番号}」をチェックアウトする
    - 例: yamamoto_http1
2. 「{自分の名前}_http{STEP番号}」で実装を行う
3. 実装完了後、実装者はissueに紐付けるかたちでプルリクを作成する
    - Reviewers: 各STEPのレビュワー
    - Assignees: 実装者
    - Comment: 以下の形式に従う
      - 各ステップのissue番号を記載(STEP1 なら #1)
      - 各ステップのissue内容をコピペして、チェックボックスで進捗管理
4. Slackで実装者がレビュワーにプルリク作成の旨を通知
    - チャネル: #zzz_17training_server
    - 形式: メンション付きでレビュー依頼を出す
      - 例: @ryohei.yamamoto STEP8のレビューをお願いします。
5. レビュワーはレビューを行い、コメントを残す
6. Slackでレビュワーが実装者にレビュー完了の旨を通知
7. 実装者はレビュー内容に応じて、修正を行い、再度レビュー依頼を投げる
8. レビュワーはレビューOKであれば、プルリクをマージする

上記の手順で各STEPの実装を進めていく

<br>

# 参考資料
## Oracle
https://www.oracle.com/index.html <br>
※ページ上部の「search」より検索

## RFC
HTTP1.1の仕様については、以下のRFCが参考になる<br>
1. Message Syntax and Routing<br>
https://tools.ietf.org/html/rfc7230
2. Semantics and Content<br>
https://tools.ietf.org/html/rfc7231
3. Conditional Requests<br>
https://tools.ietf.org/html/rfc7232
4. Range Requests<br>
https://tools.ietf.org/html/rfc7233
5. Caching<br>
https://tools.ietf.org/html/rfc7234
6. Authentication<br>
https://tools.ietf.org/html/rfc7235

## JavaDoc
JavaAPIの公式ドキュメント<br>
http://docs.oracle.com/javase/8/docs/api/