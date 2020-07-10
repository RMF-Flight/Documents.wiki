# [制御]C, CPP言語の開発環境構築(macOS)

2020 7/10(金) 石関 記録

1. ソフトウェア「Xcode」をインストールする
 * ターミナルにて次のコマンドを入力   `xcode-select --install`
 * その際に"コマンドラインデベロッパツール"をインストールするか聞かれるので、インストールを選択
 * gcc(コンパイラ)が正常にインストールできたか確認するため、ターミナルにて次のコマンドを入力   `gcc --version`

以下のように表示が出てくればok
> $ gcc --version
Configured with: --prefix=/Applications/Xcode.app/Contents/Developer/usr --with-gxx-include-dir=/usr/include/c++/4.2.1
Apple LLVM version 8.1.0 (clang-802.0.42)
Target: x86_64-apple-darwin16.0.0
Thread model: posix
InstalledDir: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin


2. エディタをインストールする
 * [VSCode公式サイト](https://code.visualstudio.com/download)からmacOS用のVSCodeをインストールする
 * 拡張機能をインストールする(部隊会議に実施予定)
