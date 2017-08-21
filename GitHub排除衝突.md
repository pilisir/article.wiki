## 為何產生衝突(conflict)
### 多人開發
多人共同開發，雖然只有一個分支(branch)，但每個人有自己的 commit，此時若修改到同一個檔案，就會有 commit 先後的問題，因此較晚 commit 的版本，需要先做 merge 才能 commit，若過程中異動到另一位開發者所修改的同一個檔案，就有衝突的存在，有衝突就必須要排除，才能合理的做 commit，否則就失去了版本控制的意義了。
### 單人開發，但多個分支
只有一個人開發，為何會有衝突呢？主要是 repository 存在多個分支，一個為發展新功能(feature)，另一個可能是修改錯誤(bug)。當兩個分支各自修改到同一個檔案時，若要 merge 或 rebase，一樣就會產生衝突需要排除。
## 衝突表現方式
```
<<<<<<< HEAD
m42
=======
c42
>>>>>>> {branch_name}
```
<<<<<<< HEAD 到 ======= 之間為目前分支的內容  
======= 到 >>>>>>> {branch_name} 之間為被 merge 的分支內容
## 解決衝突
### 如何解決?
其實很簡單，你只要移除那些怪怪符號，然後把這中間的兩個範圍合併，接著再做 add 及 commit 的動作即可。
### 衝突表現很不友善
其實剛開始看到這些符號，覺得很納悶，怎麼 GitHub 會用這樣的形式表現來讓使用者來解決衝突，在 eclipse 上用 subversion plugin 時，比對衝突也有個 compare tool 吧，Git 一點都不友善。這我一開始的想法，我也有想過，把這些內容複製到其他 compare tool 上，合併完畢之後，再複製回來就好了，但後來想想，檔案多衝突也多的時候，難道要這樣搞嗎，Git 那麼多人用，難道真的這麼麻煩。  
於是開始研究如何用工具解決衝突，首先在[這裡](http://yodalee.blogspot.tw/2013/03/vimdiffgit-merge-conflict_28.html)找到以指令的方式打開 Git 內建的比對工具
```
git mergetool
```
整篇看下來，果真潮，但我笨手笨腳的，用起來真是太慢了，所以果斷放棄，但也因為這篇介紹，讓我了解，原來 Git 是有支援比對工具的概念，而且比對時，也不會出現那一堆怪符號。
### TortoiseGit
鼎鼎大名的[小烏龜](https://tortoisegit.org/)，以前用 cvs 跟現在的 svn，都有接觸過這套整合檔案總管的版控工具，而小烏龜也有支援 Git，於是就從這個比較面熟的工具下手，發現之前學習 Git 時都用指令在操作，改用 TortoiseGit 後真的是很舒服，圖形化介面及選單讓輸入指令所花費的時間減少，效率提升很多，但之前學的指令也不是沒用，很多步驟跟概念用指令一步一步做過後，印象會很深，這樣的印象也帶到 TortoiseGit 上，因此上手很快，也不枉費之前一個一個指令慢慢地 key。
### 用 TortoiseGit 解決衝突
講到小烏龜，除了提供了圖形化介面及選單來做 Git 的指令外，最重要的就他提供了比較工具，可以順便幫你解決衝突。如同 git mergetool 指令一樣，TortoiseGit 也提供了內建的比對工具，最重要的是透過這樣的工具比對，不會看到那些衝突符號，跟直接打開檔案去排除衝突又要移除這些符號比較，輕鬆很多，TortoiseGit 內建工具其實算很夠用了，但很多人推薦 [Beyond compare 4](https://www.scootersoftware.com/)(30天免費)，而 TortoiseGit 也提供設定，可以選擇自己要用的比對工具，因此就下載下來試看看。
安裝完畢後直接打開 TortoiseGit 的 settings，分別將 
* diff viewer 改為 external 並輸入
```
"C:\{install_path}\BComp.exe" %base %mine /title1=%bname /title2=%yname /leftreadonly
```
* differ viewer 下的 merge tool 改為 external 並輸入
```
"C:\{install_path}\BComp.exe" %mine %theirs %base %merged /title1=%yname /title2=%tname /title3=%bname /title4=%mname
```
接著再次在 TortoiseGit 中打開衝突檔案，就會開啟 Beyond compare 來當作比較工具了，
## 參考
### 參考網站
[mergetool介紹](http://yodalee.blogspot.tw/2013/03/vimdiffgit-merge-conflict_28.html)
[TortoiseGit設定外部比對工具](http://meegoo-tsui.github.io/blog/2014/08/04/tortoiseGit-with-BC/)