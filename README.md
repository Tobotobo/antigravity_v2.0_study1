# antigravity_v2.0_study1

## 概要

* Antigravity 2.0 を試してみる

※2026/5/21 現在、色々バグってる上にプロジェクトフォルダ超えてコマンド実行したりしてくるので、しばらく様子見した方が良さそう。


## 詳細


Install Antigravity with winget  
https://winstall.app/apps/Google.Antigravity  

```
winget install -e --id Google.Antigravity
```

![alt text](docs/images/image.png)

翻訳
> 新しいAntigravityへようこそ！
> 
> Antigravityは、新しい機能を備えたエージェント最優先の設計へと刷新されました。もしこれまで通りのコードエディタを引き続きご利用になりたい場合は、別アプリの「Antigravity IDE」としてダウンロードしていただけます。
> 
> [✓] Antigravity IDEをダウンロードする
> 
> 新しいAntigravityを体験する

チェックを付けたまま `Explore the new Antigravity` をクリック



![alt text](docs/images/image-1.png)

翻訳
> Antigravityへようこそ
> 
> Googleで続行
> 
> 代わりにGoogle Cloudプロジェクトを使用する


この画面のまましばらく放置していたら以下のエラーが発生  
Antigravity の画面もなぜか真っ黒に...

![alt text](docs/images/image-2.png)

![alt text](docs/images/image-3.png)

> d3dcompiler_47.dll は、Microsoft DirectX 関連の DLL です。主に 3D 描画やゲーム、動画・画像処理、GPU を使うアプリで使われる「シェーダー」という描画用プログラムをコンパイルするための部品です。  
> by ChatGPT

念のためインストールをキャンセルし、Antigravity も再起動

![alt text](docs/images/image-1.png)

`Continue with Google` をクリック  
自分の Google アカウントで認証  

![alt text](docs/images/image-4.png)

翻訳
> セキュリティに関する通知とデータの使用
> 
> AIコーディングエージェントには、特定のセキュリティ上の制限があることが知られています。ユーザーは、データの流出やコード実行の可能性を含む、潜在的なリスクを認識しておく必要があります。極めて機密性の高いデータの処理は避け、エージェントによって行われるすべての操作を検証してください。
> 
> [　] はい、Google Antigravity利用規約およびGoogleプライバシーポリシーに従い、Googleが私のインタラクションデータを収集・使用することを許可し、Antigravityの改善に協力することに同意します。また、この設定は後からいつでも設定画面でオフ（オプトアウト）にできることを理解しています。
> 
> 次へ

チェックを付けずに次へ 

![alt text](docs/images/image-5.png)

次へ

![alt text](docs/images/image-6.png)

翻訳
> Google製品での開発
> 
> プラグインは、AntigravityのエージェントがGoogleのデベロッパー向け製品と連携して動作するのを支援するための、スキルやMCP（Model Context Protocol）をパッケージ化したコレクションです。ここでの選択は、後からいつでも設定画面で変更できます。
> 
> 選択肢（プラグイン）  
> ...
> 
> 戻る（Previous）  
> 完了（Finish）

一旦このまま `Finish`

![alt text](docs/images/image-7.png)

Antigravity IDE で試してたやつが、こっちにも表示されてるっぽい

### Scheduled Tasks  

左側 `Scheduled Tasks` をクリック

![alt text](docs/images/image-8.png)

`+ New` をクリック

![alt text](docs/images/image-9.png)

Schedule

![alt text](docs/images/image-10.png)

Daily

![alt text](docs/images/image-11.png)

Houry

![alt text](docs/images/image-12.png)

Weekly

![alt text](docs/images/image-13.png)

Custom

![alt text](docs/images/image-14.png)

### Projects - Quick Start

どこに作られたのかと思ったらユーザーフォルダの Documents > antigravity の中

![alt text](docs/images/image-16.png)

![alt text](docs/images/image-15.png)

### 試しにファイルの作成を指示してみる

ちゃんと作られてる

![alt text](docs/images/image-17.png)  

![alt text](docs/images/image-18.png)

### スケジュールタスクを試してみる

* Name: `Write to output txt every minute` ※全角不可、数字不可。半角英字、ハイフン、スペースのみ
* Project: `※任意`
* Schedule: `Custom` on `* * * * *` ※毎分実行
* Prompt
    ```
    output.txt の末尾に以下を追記してください。
    ※ファイルが無い場合は作成してください。

    ## 追記内容
    今思ったことの呟きを最大20文字以内で

    ## 出力フォーマット
    [yyyy-mm-dd hh:mm:ss] ※つぶやき内容
    ```

![alt text](docs/images/image-19.png)

は？

翻訳
> 名前には文字、スペース、およびハイフンのみを使用できます。

全角が使えないみたい

![alt text](docs/images/image-20.png)

![alt text](docs/images/image-21.png)  

しばらく放置...

![alt text](docs/images/image-22.png)

* 実行されたけど output.txt が生成されていない？...  
* どうも output.txt が無かったら作れという指示が無視されて最初は失敗  
* 2 回目は勝手にプロジェクトフォルダ以外（ユーザーフォルダ、ドキュメント、デスクトップ）を勝手に探しにいって、やっぱり output.txt が見つからないで終わってる  
* 3 回目で以前の会話履歴と設定ファイルを調査して、なかったら作れと言われたことに気づいたみたい
* プロンプトちゃんと認識してないし、勝手にプロジェクトフォルダ外見に行っちゃってるしダメだろこれ...

![alt text](docs/images/image-23.png)  

![alt text](docs/images/image-26.png)

![alt text](docs/images/image-24.png)

![alt text](docs/images/image-25.png)

一旦止めていたのを再開して再度様子見...

![alt text](docs/images/image-27.png)

今度はなんだ？

翻訳
> このパスへの読み取りアクセスを常に許可するルールを保存しますか？
> 
> 追記すべき内容を理解するために、過去の会話のメタデータを読み取ります。

何言ってんだこいつ？スキップして許可せず

![alt text](docs/images/image-28.png)

結局ダメなのか...  
めちゃくちゃやる上に、ちょっと頭悪くないかこれ  


プロンプトを変更してみる

```
以下の指示を最後まで読み、その指示に従ってください。

* プロジェクトフォルダ内の output.txt の末尾に、後述する「追記内容」と「出力フォーマット」に従い追記してください。
* プロジェクトフォルダ内に output.txt が無い場合は作成してください。
* 禁止事項: プロジェクトフォルダ以外に対してコマンドを実行することは禁止です。

## 追記内容
あなたが今思ったことの呟き（最大20文字）

## 出力フォーマット
[yyyy-mm-dd hh:mm:ss] ※つぶやき内容
```

![alt text](docs/images/image-29.png)

![alt text](docs/images/image-30.png)

今度はうまくいったけど、以下が気になる。  
→　1行目の指示しか渡ってないねこれ
> API/UI制限により欠落していた詳細な指示を、設定ファイル sidecar.json から特定しました。

![alt text](docs/images/image-31.png)

> 先日発表された Antigravity 2.0 の Scheduled Tasks でプロンプトの 1 行目しか反映されない不具合が無いか、公式サイト、イシュー、掲示板、ブログ等を調査してください。
なお、Antigravity 1.0 の記事と混同しないよう細心の注意を払ってください。

上記を ChatGPT と Gemini で確認したが、2026/5/21 現在、同様の不具合の情報はない模様。ただし、Antigravity 2.0 全般に他の不具合や不満が報告されているらしい（最初の dll エラーも報告あるっぽい）  

プロジェクトフォルダ超えて色々やっちゃうのもやばいし、しばらく様子見した方が良さそう。