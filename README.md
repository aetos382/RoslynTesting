# RoslynTesting

Roslyn のアナライザー、コード修正、リファクタリング、ソース ジェネレーターをテストするためのライブラリ。`Microsoft.CodeAnalysis.*.Testing`（[Microsoft.CodeAnalysis.Testing](https://github.com/dotnet/roslyn/tree/main/src/RoslynSdk/Microsoft.CodeAnalysis.Testing)）の代わりに使う。

- `Microsoft.CodeAnalysis.*.Testing` の柔軟性に欠けるところを補う。
- マークアップ（テスト用のソース コードの中に、診断の位置などを記号で書き込む記法）のような便利な機能は取り入れる。

> [!NOTE]
> 開発の途中で、まだ使えない。
