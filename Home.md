Welcome to the ap3_pc_android wiki!

## aoi用 git操作メモ

```
 1.  cloneする (pullする)
  $ git clone http://github.com/2019-miraikeitai-org/ap3_pc_android ($ git pull)
 2.  状態を確認する
  $ git branch # ブランチの状態が見える
  $ git log    #  コミットログの確認 
 3.  ブランチを切る
  $ git checkout -b aoi
 4.  ブランチ確認
  $ git branch
 5.  編集
 6.  編集を確認
  $ git diff
 7.  コミット
  $ git commit -m "コミットメッセージ"
 8.  コミット確認
  $ git log
 9. git push --set-upstream origin aoi
 10. chromeでgithubのページを見て pull request をだす。 mergeする。 (リモート)ブランチを消す
 11. (ローカル)ブランチを消す
  $ git branch -d aoi
```