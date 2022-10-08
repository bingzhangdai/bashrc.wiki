## Variable

Bash 一共有6种变量
1. int，整型，`alias int='declare -i'`
2. env，环境变量，`alias env='declare -x'`，也可以用`export`
3. str，最常见的 shell 变量，`alias str='declare --'`，也可以不声明直接使用
4. ref，引用，用作变量别名，`alias ref='declare -n'`
5. arr，indexed array，数组，`alias arr='declare -a'`
6. map，associative array，`alias map='declare -A'`

`decltype`可以拿到变量的类型，`pprint`类似于 Python 的 pretty-print。
```bash
$ decltype BASH_SOURCE 
arr
$
$ pprint BASH_SOURCE
arr BASH_SOURCE = { '/Users/bidai/.bashrc.git/lib/var.lib.bash', '/Users/bidai/.bashrc.git/plugins/type.plugin.bash' }
$
$ map test_map
$ test_map['hello']='world'
$ pprint test_map
map test_map = {
    'hello': 'world'
}
$
$ ref test_ref=test_map
$ pprint test_ref
ref test_ref = 'test_map'
map test_map = {
    'hello': 'world'
}
```

### Array
### Map