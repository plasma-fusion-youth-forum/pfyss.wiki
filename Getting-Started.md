ここはGithubとGitを用いたコード開発が初めての方向けに、まずやるべきことを列挙しています。

##  目次
- [GitHubアカウントを作成する](#GitHubアカウントを作成する)
- [開発チームに入る](#開発チームに入る)
- [Gitをインストールする](#Gitをインストールする)
- [VScodeについて](#VScodeについて)
  - [インストールすべき拡張機能](#インストールすべき拡張機能)

## GitHubアカウントを作成する
GitHubアカウントを持っていない人はまず、アカウントを作成しよう.
https://github.com

## 開発チームに入る
`pfyss`リポジトリは公開リポジトリなので誰でもダウンロードして編集可能ですが、開発チームに入った方が何かと便利なので、開発担当になった人はまず、前任者や管理者から[フォーラムweb開発チーム](https://github.com/orgs/plasma-fusion-youth-forum/teams/web)に招待してもらいましょう。

## Gitをインストールする
htmlファイルなどを編集して行くわけですが、そのバージョン管理にGitを用いています。
Gitを自分の開発環境にインストールしましょう。
インストール方法は様々ありますが、本家のURLをここでは貼っておきます:
https://git-scm.com

Gitの基本的な概念やコマンド(commit, branch, pushなど)の使い方についてはこちらのwebページで学習できます: https://learngitbranching.js.org/?locale=ja


## VScodeについて
htmlファイルなど、コード編集する際のソフト(エディター)として、[Visual Studio Code (VScode)](https://code.visualstudio.com)が現在(2023年)の主流です。
特にエディターにこだわりがなければこれをインストールしましょう。

### インストールすべき拡張機能
vscodeは様々な拡張機能(extensions)によってコード開発を支援してくれます。ここでは本開発におけるおすすめ拡張機能を列挙します.

#### Git関連
| 名前 | 説明 |
------|------
| [Git Graph](https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph) | Gitのbranchをグラフで可視化したり、簡単なコマンド(リセットなど)をGUIで実行できる 📈  |
| [Gitmoji](https://marketplace.visualstudio.com/items?itemName=seatonjiang.gitmoji-vscode) | コミットにどんな内容か表す絵文字を付けれるようになる 🔧  |

#### Web関連
| 名前 | 説明 |
------|------
| [Live Preview](https://marketplace.visualstudio.com/items?itemName=ms-vscode.live-server)* | 作成したhtmlファイルなどからwebページを表示してくれる機能。ローカル環境でwebページがきちんと機能するか知るのに必要 🌐  |
| [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) | web開発に関係するコードのフォーマット機能 🎨 |
| [HTML CSS Support](https://marketplace.visualstudio.com/items?itemName=ecmel.vscode-html-css) | CSSスタイルに関する補完機能など 🎨 |
| [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) | JavaScriptのコードに対するリンター(コードの問題点を指摘してくれるツール) 🚨  |

#### その他
| 名前 | 説明 |
------|------
| [vscode-icon](https://marketplace.visualstudio.com/items?itemName=vscode-icons-team.vscode-icons) | ファイルなどのアイコンの見栄えが変わる 💄  |

*必須機能
