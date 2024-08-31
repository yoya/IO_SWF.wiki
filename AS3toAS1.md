

# AS3 => AS1 conversion

## はじめに

Stack の挙動はほぼ同じ。
local_0 等のスコープや。namespace が AS3 だけの機能。
global を使う縛りをかければ AS1 に変換はできる。はず。。
AS3 は型があるが、AS1 は型がない(自動で切り替わるコンテナ)

分岐命令のオフセットが、当然命令長の問題で AS3 => AS1 で変化するので、そこは再計算。


## setproperty

=> SetVariable


