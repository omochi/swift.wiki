デリファレンスを全部アクセサ経由に書き換えようとしたが、
対応箇所的に厳しいし `char*` 系のユーティリティとの兼ね合いも厳しいので、
`formToken` 巻き戻しを受け入れることにした。

---

Lexer には ArtificialBOM というフィールドがあって、
これが 非 null のときにそこが BufferEnd とみなされるようになっているが、
BufferEnd へのアクセスは依然として行われていて、
トークンを切り出すところでそこをはみ出していたら eofトークンにするという実装になっている。
これはややこしい。

このため、subLexer の範囲の終わりがトークンの途中になっていた場合、
subLexerはその範囲を超えた先の文字を含むトークンを作り出す。
コンパイラの実際の動作ではそのような呼び出しは生じないだろうが、
Lexer 単体の挙動としてみるとバグだと思う。

ArtificialBOM は SubLexer を作るときに範囲を切り詰める事が目的なので、
バッファの終端の扱いと、 subLexer の終端の取り扱いが共通のコードで書ければシンプルになるし、
eofトークンへの切り戻しロジックは不要になる。

そこで `ArtificialBOM` フィールドを削除して、 `AccessEnd` フィールドを追加する。
これは通常は `BufferEnd` と同じアドレスを指すが、
SubLexer ではその終了位置を指す。

また、 `CurPtr` を直接デリファレンスする代わりに、
`AccessEnd` 以降では null 文字を返す関数を用意する。
これを使うことで、バッファアクセスの処理が通常と SubLexer で共通化できる。


---

また他に Lexer には CodeCompletion を表す null 文字がある。
よって Lexer が読み取る char には、 0x00-FF に加えて、
subLexer の終端と、 CodeCompletion マークの 258種類があることになる。
そこでこれを LexerCharacter と型付けして、
CurPtr を参照する代わりにメソッドを呼び出すようにする。
メソッドの内部では ArtificialBOM のチェックを行って、
subLexer の終端では null 文字を返すようにする。

---

```

TEST_F(LexerTest, SubLexerEndOverToken) {
  const char *Source = "abcdef";
  
  LangOptions LangOpts;
  SourceManager SourceMgr;
  unsigned BufferID = SourceMgr.addMemBufferCopy(StringRef(Source));
  
  Lexer L(LangOpts, SourceMgr, BufferID, /*Diags=*/nullptr, /*InSILMode=*/false,
          CommentRetentionMode::None, TriviaRetentionMode::WithoutTrivia,
          0, 3);
  
  Token Tok;
  
  L.lex(Tok);
  ASSERT_EQ(Tok.getKind(), tok::identifier);
  ASSERT_EQ(Tok.getText(), "abc");
  ASSERT_EQ(Tok.getLoc(), SourceMgr.getLocForOffset(BufferID, 0));
  
  L.lex(Tok);
  ASSERT_EQ(Tok.getKind(), tok::eof);
  ASSERT_EQ(Tok.getLoc(), SourceMgr.getLocForOffset(BufferID, 3));
}
```
