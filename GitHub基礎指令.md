## 狀態
### 檔案狀態
* 未追蹤(Untracked files)：在最後一次 commit 後，才產生的新檔案。
* 已更改(Changes not staged for commit)：最後一次 commit 後，又變動過的已存在檔案，尚未做 add 的動作。
* 等待提交(Changes to be committed)：執行 add 後的檔案，會放在暫存區(stage)。
* 已提交(Committed)：將放在暫存區的檔案提交至儲存區(Repo)。
## 指令
指令前面一律加上 git 。
### 基本指令
* init：於資料夾下建立 .git 資料夾，同時將該資料夾視為一個 local repository，開始版控。
* add：將檔案從工作目錄(WD)放到暫存區(stage)，檔案狀態改變為`等待提交`。
* commit：將狀態為`等待提交`的檔案做提交，產生一個新版本。若要描述本次提交版本的描述
  * -m：可以增加 -m 的參數，如 git commit -m "在這描述"。
* reset：將檔案從暫存區(stage)取消，回復到原工作目錄(WD)下的狀態。
  * rm：也可單獨取消一個檔案，git rm --cached {file_name.extend}
* status：查看檔案狀態。
* log：查看該分支歷程。
  * --oneline：，如果要看簡易版，後面可以增加參數 --oneline。
### 版控指令
* branch：查看目前的分支，前面有 * 號代表目前工作目錄(WD)下的分支。
  * {branch_name}：建立一個分支，如 branch hotfix，則建立出一個名為 hotfix 的 branch。
  * -d：刪除分支，若需要合併但尚未合併，則無法刪除。
  * -D：強制刪除分支，不論該分支是否需要與其他分支做合併。
* checkout：切換分支到當前的工作目錄(WD)。
* rebase：將該目前分支下的內容，更新至指定分支的內容，可能產生衝突。
* merge：將指定分支合併到目前工作目錄(WD)的分支，可能產生衝突。
  * {branch_name}：合併一個分支，如 merge hotfix。
* reflog：查看分支的歷程，查看的動作包含 commit, reset, checkout, merge 等。
* stash：將分支目前的內容暫存，而不 commit，以便 checkout 到其他目錄做事。
  * list：查看目前有哪些暫存
  * pop：取回暫存。
### 遠端指令
* clone：從遠端將 repository 複製下來。如 https://github.com/{GitHub帳號}/{repo_name}.git
* push：將本地的 repository 的分支上傳至遠端的 repository 的分支。
* remote：查看遠端
  * add：將本地的 repository 連結至遠端。如 git remote add origin https://github.com/{GitHub帳號}/{repo_name}.git
  * -v：查看遠端的資訊。
* fetch：將遠端 repository 的分支版本先下載。
* pull：將遠端 repository 的分支版本下載並且 merge 到本地端。

## 參考
### 推薦網站
[Git教學](https://kingofamani.gitbooks.io/git-teach/content/chapter_2/compare.html)詳細