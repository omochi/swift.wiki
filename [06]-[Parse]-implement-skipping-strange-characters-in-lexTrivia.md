lexTrivia は未完成で、lexImplにおいてスキップするパターン全てを網羅できていない。
文字列途中のヌル文字、不正なUTF-8シーケンス、不正な文字の3つの場合がある。
不正な文字にはunknown token扱いになるものもあるが、
FixItで空白への置換を促すとともにパーサ上は空白として扱うものはスキップされる。

これらの実装がlexTriviaにもTODOとして書かれている。
だが、これを実装する上では、同時に診断メッセージの送出も必要になる。
すると、診断メッセージの送出挙動のテストが必要になる。
既存のものはswiftcをlitで叩くものだけど、これらはlibSyntaxを有効化しないので同じようには書けない。

ちなみにその有効化のフラグは上流で `LangOptions::KeepSyntaxInfoInSourceFile` として表現される。

swift-syntax-testという実行ファイルがあって、
これがlibSyntaxのテストをするための生ツールになっている。
utilsには更にそれをラップしたround-trip-syntax-testというスクリプトもある。

swift-syntax-testには複数の実行モードがあるが、
round-trip-lexモードにおいて、引数で渡してるDiagが本体処理に渡されていなくて動作していない。

さらにその根っこに`swift::tokenizeWithTrivia`があるのだが、
これを`swift::tokenize`と統合したい、というTODOがあった。

tokenizeWithTriviaでespacedIdentifierの場合に前後のtriviaにbacktickを付け足してるけど・・・これは・・・
