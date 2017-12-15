# PR下書き

現在の Lexer は UTF-8 BOM を読み飛ばす機能と、shebang を読み飛ばして警告を出力する機能があるが、それぞれ独立に実装されているため、組み合わせるとうまく動かない。

ファイルの先頭に UTF-8 BOM があり、その次に shebang がある場合、shebang についての警告が出力されない。

この PR はこの問題の修正と、UTF-8 BOM と shebang の取り扱いの改良をする。

設計を以下に示す。

`#!` はファイル先頭にある場合は shebang だが、そうでない場合はただの不正な文字だ。ただし、ファイル先頭に BOM がある場合は、 BOM 直後の `#!` も shebang であるはずだ。そこで、 Lexer に UTF8BOMEnd フィールドを定義して、 BOM の終了位置を記憶するようにする。BOM が無い場合はそれはファイル先頭と同じとする。

また、設計方針について考える上で、 SwiftSyntax との組み合わせも考慮する必要がある。現在 SwiftSyntax では BOM を LeadingTrivia として保持できない。Lexer のコンストラクタですでに読み飛ばされているからだ。しかし、 SwiftSyntax がソース編集のためのAPIである事を考えると、BOM の有無を保存する機能が必要だろう。

SwiftSyntax が他のコメント文などと同様に、 lexTrivia 関数で BOM を取り扱うためには、 Lexer の CurPtr が BOM より手前をさしていなければならない。そこで、 BOM の分だけ CurPtr をすすめる処理を、lexImpl の冒頭で lexTrivia を呼び出した後に行うようにする。

Lexer 内部で BufferStart が参照されている箇所が他にもいくつかあるが、 バッファの先頭を意味している場合だけではなく、 ソースコードの先頭を意味している箇所がある。これらは BufferStart ではなく UTF8BOMEnd を参照するのが正しい。

getStateForBeginningOfTokenLoc では改行かバッファ先頭までポインタを巻き戻すため、初回は BOM をスキップしていても、 BOM より左まで巻き戻ってしまう。この結果、コメントが AttachToNextToken モードの場合に、レストア前後でトークンのコメントが異なってしまう。





