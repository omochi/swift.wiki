このPRはCRLFのサポートをlibSyntaxに追加する。
CRLFは新しいトリビアであるTriviaKind::CarriageReturnLineFeedとして追加される。

Lexerでこれをパースするロジックをシンプルに記述するために、
TriviaPieceにtrySquashメソッドを追加し、
TriviaにappendOrSquashメソッドを追加した。

これは、NewlineやCarriageReturnLineFeedなど、Countで長さを保持するTriviaKindを、
一つのTriviaKindに合成してCountを増加させる合成処理だ。

そして、Lexerで保持しているLeadingTriviaとTrailingTriviaの型を、
TriivaListからTriviaに変更した。

---

This PR add CRLF support to libSyntax.
CRLF is added as new Trivia which is `TriviaKind::CarriageReturnLineFeed`.

To write simply parse logic in Lexer,
I added `trySquash` method to `TriviaPiece`,
`appendOrSquash` method to `Trivia`.

This is process that compose TriviaKind which keeps length by Count
such like Newline or CarriageReturnLineFeed to one TriviaKind and increase Count.

Then, I changed type of `LeadingTrivia` and `TrailingTrivia` in Lexer from
`TriviaList` to `Trivia`.
