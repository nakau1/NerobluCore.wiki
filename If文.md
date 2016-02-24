# If文
## 評価式
**評価式は原則括弧では囲まない**
```swift
// ◯
if a == b {
    something
}
// ☓
if (a == b) {
    something
}
```
ただし、複数の評価式で複雑になる場合は下記のように括弧で囲むことができる
```swift
if (a == b) || (0 <= c) && (c <= max) {
    something
}
```
評価式が複雑になる場合は事前にわかりやすい変数名に評価を入れておくことが好ましい
```swift
let isEqualText = (a == "hoge")
let validIndex = (0 <= index && index <= max - 1)

if isEqualText || validIndex {
    something
}
```
