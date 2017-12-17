libSyntaxのTriviaはTriviaPiece によってRun Length Encodingによってデータを保持する。
そのためLexerでは記号の連続する数を調べてからTriviaPieceを生成している。

しかし、記号の連続する数を事前に調べなくとも、 
TriviaPieceを追加する際に、末尾のTriviaPieceと比較して、
同じ種類であれば1つのTriviaPieceとして合成すれば、
Lexerの実装をシンプルにすることができる。

この機能をTriviaにメソッドとして追加しておけば、
後にUTF-8 BOMとshebangをどちらもgarbageTextとしてTrivia化する際や、
改行コードを LF, CR, CRLF の3種類に区別する際にも、
コードがシンプルに保てるだろう。

このPRではこの機能をTriviaに`try_squash`メソッドと`push_back_or_try_squash`メソッドとして追加する。
また、Lexerで`TriviaList`を使っているが、これを`Trivia`に置き換えることで、これを利用する。