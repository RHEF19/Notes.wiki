**ScriptBlockを受け取る側の関数をModule化すればそうなる。むしろそれしかない。**  
ファイルを分けるほどではない場合は次のようにする。
```PowerShell
Set-StrictMode -Version "Latest"

$null = New-Module -ScriptBlock {
        # ScriptBlockを受け取ってそいつに値を渡す関数。（勝手に変更できない。）
        function fun1([scriptblock]$sb) {
            $var1 = 100 # ←呼び出し元と同じ名前で衝突があり得る。
            & $sb $var1
            "fun1: $var1"
        }
    }

# 勝手に変更していい（≒自前の）関数。
function fun2([int]$par1) {
    $var1 = $par1 # ←このvar1を書き換えたいが、$Script:では参照できない。
    fun1 -sb {
            $var1 = ($var1 + 1)
        }
    "fun2: $var1"
    return $var1
}

fun2 10 # ←ここで11になってほしい。
fun2 20 # ←ここで21になってほしい。
```

やっとこれが得られる。
```
fun1: 100
fun2: 11
11
fun1: 100
fun2: 21
21
```

***

元々の問題。
```PowerShell
Set-StrictMode -Version "Latest"

# ScriptBlockを受け取ってそいつに値を渡す関数。（勝手に変更できない。）
function fun1([scriptblock]$sb) {
    $var1 = 100 # ←呼び出し元と同じ名前で衝突があり得る。
    & $sb $var1
    "fun1: $var1"
}

# 勝手に変更していい（≒自前の）関数。
function fun2([int]$par1) {
    $var1 = $par1 # ←このvar1を書き換えたいが、$Script:では参照できない。
    fun1 -sb {
            $var1 = ($var1 + 1)
        }
    "fun2: $var1"
    return $var1
}

fun2 10 # ←ここで11になってほしい。
fun2 20 # ←ここで21になってほしい。
```

しかし得られる結果はこれ。
```
fun1: 100
fun2: 10
10
fun1: 100
fun2: 20
20
```

$sbをドットで呼ぶとか、fun1をドットで呼ぶとか、できるだけシンプルな方法を探しても無理。
```PowerShell
& $sb $var1
```
```PowerShell
. $sb $var1 # fun1の$var1が書き換えられるのでNG。
```
$var1を[ref]にするとか何らかの参照にするとできるが、変数が増えるとコードが煩雑になる。