### デプロイ

mainブランチにpushされたタイミングでデプロイされる  

**初期設定の手順**  
.github/workflows/gh-pages.ymlの作成  
Settings>Pages>Branchでgh-pagesを選択  

参考：[Gatsby のサイトを GitHub Actions で GitHub Pages にデプロイ](https://qiita.com/peaceiris/items/2f6d83802f2aefa66f9d)  

### ドメイン設定

GitHub PagesのCustom domainに入力してSaveした時点でgh-pagesブランチにCNAMEファイルが作成される。

公式ガイド：[GitHub Pages サイトのカスタムドメインを管理する](https://docs.github.com/ja/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)  
参考：[GitHub Pagesに独自ドメインを設定する方法](https://zenn.dev/donchan922/articles/59c54fe659128294bb65)

### CNAME

mainにpushする際にビルドが走るがCNAMEファイルが消えてしまう。  
workflowの中で作成する処理を追加したら良いらしい。参考：[GitHub Pagesでデプロイしたサイトに...](https://qiita.com/teracy164/items/d8ed19b9927adcf05ed1)  
CNAMEの内容はGitHubのRepository secretsで管理。