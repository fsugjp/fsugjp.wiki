----
#### [[Home]] >> F# ことはじめ >> エディタ・IDEのセットアップ
* **Prev:** [[インストール]]
* **Next:** [[プロジェクト・ソリューションの構造]]
----

.NET Core SDK を入れただけで F# コードをコンパイルする用意はすでに整っているが，実際に F# でプログラミングをするには
やはりシンタックスハイライトや補完などを持ったエディタが必要だろう．
複数のエディタ向けに F# 用のプラグインが用意されているので，好きなものを選ぼう．

## Ionide-VSCode

[Ionide](http://ionide.io/) は F# 用のクロスプラットフォームな開発用ツールを作っている団体で， Ionide による VSCode
用の F# サポート拡張機能が [Ionide-VSCode](https://marketplace.visualstudio.com/items?itemName=Ionide.Ionide-fsharp) である．

クロスプラットフォーム対応のものでは現状最も機能が充実しているため，特にこだわりがなければ Ionide-VSCode をお勧めする．

VSCode を起動し， `Ctrl-P` で Quick Open ダイアログを出した後，`ext install Ionide.Ionide-fsharp` と入力して Enter キーで実行することでインストールできる．

## Ionide-Vim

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

## emacs-fsharp-mode

## Visual Studio Community

## JetBrains Rider