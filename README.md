# Go를 위한 BDD·ZDD 패키지

[English](README.en.md)

커누스의 [BDD14](https://www-cs-faculty.stanford.edu/~knuth/programs/bdd14.w)와
[BDD15](https://www-cs-faculty.stanford.edu/~knuth/programs/bdd15.w)를 Go로 옮긴
것이다. 불 함수는 BDD로, 집합족은 ZDD로 다루며 변수 재정렬은 둘 다 지원한다.

## 설치

```sh
go get github.com/sjnam/bdd
```

## 사용법

```go
// BDD: 불 함수
b := bdd.New()
x1, x2, x3, x4 := b.Var(1), b.Var(2), b.Var(3), b.Var(4)
f := b.And(b.Xor(x1, x2), b.Or(x3, x4))    // (x1⊕x2) ∧ (x3∨x4)
fmt.Println(b.Count(f))                    // 해의 수: 6

// ZDD: 집합족. 원소 수를 미리 정한다.
z := bdd.NewZDD(5)
g := z.Universe()                          // 부분집합 전부
for i := range 5 {                         // 5각형에서 이웃한 두 점을 품은 것을 뺀다
    edge := z.Join(z.Elt(i), z.Elt((i+1)%5))
    g = z.Diff(g, z.Join(edge, z.Universe()))
}
fmt.Println(z.Count(g))                    // 독립집합의 수: 11
```

- 쓰지 않는 `Func`은 저절로 풀린다. 큰 계산 중에는 `f.Free()`로 바로 놓아도 된다.
- `BDD`나 `ZDD` 하나를 여러 고루틴에서 동시에 쓸 수 없다.
- 노드는 $2^{27}$개까지 다룰 수 있다.

## API

| | BDD | ZDD |
| --- | --- | --- |
| 상수와 변수 | `Zero One Var` | `Empty Unit Universe Elt Var` |
| 기본 연산 | `And Or Xor Not Butnot Notbut Constrain` | `Union Intersect Diff Xor` |
| 삼항 | `Ite Median And3 AndExists` | `Ite Median And3 Build` |
| 고유 연산 | `Exists Forall Diff Yes No Compose` | `Join DisjointJoin Meet Delta Quotient Remainder Sym` |
| 해 | `Count All Random Eval` | `Count Subsets Random Contains MaxWeight` |
| 구조 | `Size Profile Support` | `Size Profile Support` |
| 재정렬 | `Order Swap Sift SiftAll Reorder` | `Order Swap Sift SiftAll Reorder` |
| 진단 | `Check Stats` | `Check Stats` |

BDD의 한정사(`Exists`, `Forall` 등)는 둘째 인자로 한정할 변수들의 논리곱을 받는다.

## 예제

저장소를 받아 `make`를 한 번 돌린 뒤 `go run ./examples/queens`처럼 실행한다.

| 예제 | 내용 |
| --- | --- |
| `queens` | n-퀸 |
| `indep` | 그래프의 독립집합 |
| `simpath` | 격자의 단순 경로 세기 |
| `solitaire` | 페그 솔리테어의 도달 가능한 자리 |
| `order` | 변수 차례가 BDD 크기에 미치는 영향 |
| `circuit` | 가산기 등가성 검사와 곱셈기의 크기 |
| `factor` | 곱의 합 인수분해 |
| `pentomino` | 펜토미노 타일링 |
| `bddl` | 커누스의 명령 언어를 흉내 낸 계산기 |

## 개발

이 패키지는 문학적 프로그램이다. 원본은 `.gw` 파일이므로 `.go`를 직접 고치지 않는다.
빌드에는 [GWEB](https://github.com/sjnam/gweb)이, 조판에는 LuaTeX도 필요하다.

```sh
make          # .gw에서 Go 코드를 뽑아 빌드한다
make test     # 시험을 돌린다
make pdf      # 문서를 조판한다
```

## 참고

- D. E. Knuth, *The Art of Computer Programming*, Volume 4A, 7.1.4절
