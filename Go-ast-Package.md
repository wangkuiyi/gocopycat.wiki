The following program

```go
package main

import (
	"fmt"
	"go/ast"
	"go/parser"
	"go/token"
	"reflect"

	"github.com/davecgh/go-spew/spew"
)

type nodePrinter struct{}

func (p nodePrinter) Visit(node ast.Node) ast.Visitor {
	if node == nil {
		return nil
	}

	fmt.Println(reflect.TypeOf(node))
	return p
}

func main() {
	fset := token.NewFileSet() // positions are relative to fset

	src := `package foo

func Foo(a int) {
	ast.Foo(a)
}`

	// Parse src but stop after processing the imports.
	f, err := parser.ParseFile(fset, "", src, 0)
	if err != nil {
		fmt.Println(err)
		return
	}

	// var v nodePrinter
	// ast.Walk(v, f)
	spew.Dump(f)
}
```

prints the following output:

```text
yi@WangYis-iMac:~/go/src/github.com/wangkuiyi/godecls/t (master)*$ go run a.go
(*ast.File)(0xc000114000)({
 Doc: (*ast.CommentGroup)(<nil>),
 Package: (token.Pos) 1,
 Name: (*ast.Ident)(0xc00000c180)(foo),
 Decls: ([]ast.Decl) (len=1 cap=1) {
  (*ast.FuncDecl)(0xc000056540)({
   Doc: (*ast.CommentGroup)(<nil>),
   Recv: (*ast.FieldList)(<nil>),
   Name: (*ast.Ident)(0xc00000c1a0)(Foo),
   Type: (*ast.FuncType)(0xc00000c2a0)({
    Func: (token.Pos) 14,
    Params: (*ast.FieldList)(0xc0000564b0)({
     Opening: (token.Pos) 22,
     List: ([]*ast.Field) (len=1 cap=1) {
      (*ast.Field)(0xc00006e080)({
       Doc: (*ast.CommentGroup)(<nil>),
       Names: ([]*ast.Ident) (len=1 cap=1) {
        (*ast.Ident)(0xc00000c1c0)(a)
       },
       Type: (*ast.Ident)(0xc00000c1e0)(int),
       Tag: (*ast.BasicLit)(<nil>),
       Comment: (*ast.CommentGroup)(<nil>)
      })
     },
     Closing: (token.Pos) 28
    }),
    Results: (*ast.FieldList)(<nil>)
   }),
   Body: (*ast.BlockStmt)(0xc000056510)({
    Lbrace: (token.Pos) 30,
    List: ([]ast.Stmt) (len=1 cap=1) {
     (*ast.ExprStmt)(0xc000010380)({
      X: (*ast.CallExpr)(0xc00006e0c0)({
       Fun: (*ast.SelectorExpr)(0xc00000c260)({
        X: (*ast.Ident)(0xc00000c220)(ast),
        Sel: (*ast.Ident)(0xc00000c240)(Foo)
       }),
       Lparen: (token.Pos) 40,
       Args: ([]ast.Expr) (len=1 cap=1) {
        (*ast.Ident)(0xc00000c280)(a)
       },
       Ellipsis: (token.Pos) 0,
       Rparen: (token.Pos) 42
      })
     })
    },
    Rbrace: (token.Pos) 44
   })
  })
 },
 Scope: (*ast.Scope)(0xc000010310)(scope 0xc000010310 {
	func Foo
}
),
 Imports: ([]*ast.ImportSpec) <nil>,
 Unresolved: ([]*ast.Ident) (len=2 cap=2) {
  (*ast.Ident)(0xc00000c1e0)(int),
  (*ast.Ident)(0xc00000c220)(ast)
 },
 Comments: ([]*ast.CommentGroup) <nil>
})
```