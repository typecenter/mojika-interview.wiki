## 作業のすすめ方

何か新しい作業を始める場合、以下のような手順でfeatureブランチを作成し、そこで作業を行ってください。  
作業が完了したらmasterへむけてPull Requestをだし、レビューを受けてからmasterへマージするようにお願いします。  
また、本プロジェクトの **slack** も用意していますので必要あればお知らせください。  
わからない場合はissueあるいはslackにて相談してください。

1. 作業開始にあたり、まずは **[Issue](https://github.com/typecenter/mojika-interview/issues)** を立て、何を行うかを明記する
  - Issue 作成時にタイトル直後に表示される `#10` などの番号は、CommitやPull Requestの際に必要となります `{:id}` 
2. master に直接コミットせず、あたらしく **new branch** をつくる
3. ブランチの名前は `feature/{:id}-test-branch` とする
  - `feature/`は作業ブランチをあらわすディレクトリ名
  - `{:id}` はこの作業に該当するIssue（1. で立てたもの）の番号を任意に入れてください
  - `test-branch` は作業内容を簡潔にあらわす名称をつけてください
4. 作業を行う
5. 保存のために、適切な粒度でcommitする
  - コミットメッセージは `〇〇を修正 #10` などとし **issue番号** `{:id}` を加える（該当 Issue に表示される）
6. 作業が終わったら github上で Pull Request する
7. Pull Requestでは `feature/{:id}-test-branch`ブランチ を `master`ブランチへマージするように設定をする
8. PRの本文には {:id} 番目のIssueの作業が終了した旨を書く（Issue番号を本文に書く）
9. 変更点をレビューを依頼する。大きな変更がある場合は **独断でマージしない**
10. OKの場合はPRを受け付けmasterへとマージする
  - 問題がある場合は 4.〜7. の作業をまた進める