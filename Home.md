Welcome to the StockCrawler wiki!

# How to start

## 安裝 git
Google `git` 就可以找到 Windows / Mac / Linux 對應版本的客戶端軟體。安裝的時候都選預設值即可。

## clone 專案
找一個好地方開設專門放 python 專案的資料夾，例如 `Dropbox/python` 會是個好主意！
如果你也想這麼做，那麼就跟著我們做吧！

``` shell
cd Dropbox
mkdir python
cd python
```

接著，我們就要把這個 crawler 的專案製作一個備份到你的專案資料夾下。

``` shell
git clone git@github.com:SugarTrade/StockCrawler.git
```

如果你已經正確安裝了 git，那應該就可以看到上面的指令開始跑了。沒意外的話，你會看到

```
Cloning into 'StockCrawler'...
remote: Counting objects: 6, done.
remote: Compressing objects: 100% (5/5), done.
remote: Total 6 (delta 0), reused 6 (delta 0), pack-reused 0
Receiving objects: 100% (6/6), done.
Checking connectivity... done.
```

接著我們就可以 `cd StockCrawler/` 進去一探究竟了！

# Sync

如果 github 上的源碼更新了，我要怎麼讓我電腦上的 repo 也跟著同步呢？
你會需要把 SugarTrade 的 repo 設成 upstream，以便跟你自己的 remote 區別

``` shell
git remote add upstream git@github.com:SugarTrade/StockCrawler.git
```

接著要用到 `pull` 這個指令，顧名思義就是把遠端上的東西拉下來

``` shell
git pull upstream master
```

此時如果跟你的 repo 沒有衝突， git 應該就會自動幫你合併了。

**註**：正確的做法應該是要用 ``fetch``，如果你會 ``merge``的話，請改用 `fetch`。

**未完待續**
