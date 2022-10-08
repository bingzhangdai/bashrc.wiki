一些常用的函数片段，在写一些bashrc脚本的时候会非常方便。

# Variable

Bash 一共有6种变量
1. int，整型，`alias int='declare -i'`
2. env，环境变量，`alias env='declare -x'`，也可以用`export`
3. str，最常见的 shell 变量，`alias str='declare --'`，也可以不声明直接使用
4. ref，引用，用作变量别名，`alias ref='declare -n'`
5. arr，indexed array，数组，`alias arr='declare -a'`
6. map，associative array，`alias map='declare -A'`

`decltype`可以拿到变量的类型
```bash
$ decltype BASH_SOURCE 
```
```
arr
```
`pprint`类似于 Python 的 pretty-print。
```bash
$ pprint BASH_SOURCE
```
```
arr BASH_SOURCE = { '/Users/bidai/.bashrc.git/lib/var.lib.bash', '/Users/bidai/.bashrc.git/plugins/type.plugin.bash' }
```
可以用`int`，`arr`，`map`等声明变量
```bash
$ map test_map
$ test_map['hello']='world'
$ pprint test_map
```
```
map test_map = {
    'hello': 'world'
}
```
`ref`是一个别名，修改会影响原变量
```bash
$ ref test_ref=test_map
$ test_ref['bindai']='bingzhang'
$ pprint test_ref
```
```
ref test_ref = 'test_map'
map test_map = {
    'bindai': 'bingzhang'
    'hello': 'world'
}
```

## str
* str::join

用法：`str::join [-d|--delimiter DELI] [-o|--output VAR] string...`

```bash
$ echo case 1
$ str::join 'hello' 'world'
$ echo case 2
$ str::join -d ', ' 'hello' 'world'
$ echo case 3                          
$ str::join -d ', ' -o var 'hello' 'world' '!'
$ echo $var
```
```
case 1
hello world
case 2
hello, world                     
case 3
hello, world, !
```

## arr

`arr.contains`，`arr.add`，`arr.length`

```bash
$ arr test_arr
$ arr.add test_arr 'hello'
$ arr.add test_arr 'world'
$ pprint test_arr
$ 
$ echo arr.length: $(arr.length test_arr)
$ 
$ arr.contains test_arr 'hello'
$ echo contains 'hello': $?
$ 
$ arr.contains test_arr '!'
$ echo contains '!': $?
```
```
arr test_arr = { 'hello', 'world' }
arr.length: 2
contains hello: 0
contains !: 1
```

## map

`map.contains_key`

```bash
$ map test_map
$ test_map[hello]=world
$ pprint test_map 
$ 
$ map.contains_key test_map hello
$ echo contains_key hello: $?
$ 
$ map.contains_key test_map world
$ echo contains_key world: $?
```
```
map test_map = {
    'hello': 'world'
}
contains_key hello: 0
contains_key world: 1
```