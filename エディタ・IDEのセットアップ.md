----
#### [[Home]] >> F# ことはじめ >> エディタ・IDEのセットアップ
* **Prev:** [[インストール]]
* **Next:** [[プロジェクト・ソリューションの構造]]
----

.NET Core SDK を入れただけで F# コードをコンパイルする用意はすでに整っているが，実際に F# でプログラミングをするには
やはりシンタックスハイライトや補完などを持ったエディタが必要だろう．
複数のエディタ向けに F# 用のプラグインが用意されているので，好きなものを選ぼう．

## エディタ

### Ionide-VSCode

[Ionide](http://ionide.io/) は F# 用のクロスプラットフォームな開発用ツールを作っている団体で， Ionide による VSCode
用の F# サポート拡張機能が [Ionide-VSCode](https://marketplace.visualstudio.com/items?itemName=Ionide.Ionide-fsharp) である．

クロスプラットフォーム対応のものでは現状最も機能が充実しているため，特にこだわりがなければ Ionide-VSCode をお勧めする．

VSCode を起動し， `Ctrl-P` で Quick Open ダイアログを出した後，`ext install Ionide.Ionide-fsharp` と入力して Enter キーで実行することでインストールできる．

**本 Wiki では，これを使っていることを前提として解説する．**

### Ionide-Vim

[Ionide-Vim](https://github.com/ionide/Ionide-vim) は Ionide-VSCode と同じく Ionide の提供する Vim/Neovim 用プラグインで，VSCode 版と比べて機能はやや少ないものの一般的な IDE と比べても遜色ない作りになっている．

[vim-plug](https://github.com/junegunn/vim-plug) であれば

~~~.vim
Plug 'ionide/Ionide-vim', {
      \ 'do':  'make fsautocomplete',
      \}
~~~

[dein.vim](https://github.com/Shougo/dein.vim) であれば

~~~.vim
call dein#add('ionide/Ionide-vim', {
    \ 'build': 'make fsautocomplete',
    \ })
~~~

でインストールできる．

### emacs-fsharp-mode

[emacs-fsharp-mode](https://github.com/fsharp/emacs-fsharp-mode) は F# Software Foundation により Emacs 用の F# サポートプラグインである．Ionide と共通の補完エンジンを採用しているが最新版への追従が遅れているので，アップデートを待ったほうがいいかもしれない．

[MELPA](https://melpa.org/#/fsharp-mode) を使ってインストールできる:

```emacs
(unless (package-installed-p 'fsharp-mode)
  (package-install 'fsharp-mode))

(require 'fsharp-mode)
```

## IDE

IDE 全般に言えることだが，`dotnet` コマンドを使ってできる作業も全て GUI でやるように作られているために，以降の解説で `dotnet` コマンドを使う指示があったときに IDE の機能に合わせた読み替えが必要になる場合がある．面倒な場合は IDE とは別にターミナルを開いておくなど，`dotnet` コマンドでの作業もできるようにしてほしい．

### Visual Studio Community

Windows 限定の選択肢とはなるが，豊富な機能を備えた IDE である [Visual Studio Community](https://visualstudio.microsoft.com/downloads) を使うこともできる．

Visual Studio で F# と .NET Core を使うためには，インストール時にワークロードの選択において **ASP.NET および web 開発 (ASP.NET and web development)** にチェックを入れてインストールする必要がある．また，個々のコンポーネント(Individual components)で .NET Core 関連のものにチェックが入っているか確認が必要かもしれない．

詳しいインストール手順は https://docs.microsoft.com/ja-jp/visualstudio/install/install-visual-studio?view=vs-2019 を参照．

### JetBrains Rider

唯一有料の選択肢として，JetBrains 社によるクロスプラットフォーム IDE の [JetBrains Rider](https://www.jetbrains.com/rider/) が存在している．IDE として Visual Studio Community と遜色ない機能を備えているようだ（筆者は使ったことがない）．

### Visual Studio for Mac

挙動が重く，怪しい．非推奨．

----
#### [[Home]] >> F# ことはじめ >> エディタ・IDEのセットアップ
* **Prev:** [[インストール]]
* **Next:** [[プロジェクト・ソリューションの構造]]
----