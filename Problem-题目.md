## 题目相关的数据库表

 - mo_judge_problem：题目的基本资料
 - mo_stat_problem：题目的统计信息

## 题目属性

### \`mo_judge_problem\`

 - `id`             [主键]题目唯一编号，删除题目后也不会被其他题目使用
 - `title`          题目标题
 - `description`    题目的题面，采用Markdown语法书写
 - `tag`            [全文索引]题目的标签/分类，用空格分隔
 - `extra`          题目额外信息，数据库储存PHP数组序列化后信息，供特定插件/主题使用
 - `hash`           储存测试数据的目录名，需要保密
 - `ver`            当前测试数据的版本号，每次更新数据后自增，供评测端更新缓存
 - `post_time`      题目发表时间
 - `time_limit`     每组测试数据的时间限制，单位毫秒
 - `memory_limit`   每组测试数据的内存限制，单位MiB
 - `state`          1为正常，0为锁定
 - `test_turn`      测试数据组数

### \`mo_stat_problem\`

 - `try`            提交过代码的用户数
 - `solved`         AC过此题的用户数
 - `ac`             此题的总AC数
 - `submit`         此题的总提交数

## 相关全局变量

$mo_problem[]          储存已读取的题目数据，下标为字符串题目ID

$mo_problem_stat[]     储存已读取的题目统计信息，下标为字符串题目ID

$mo_problem_failed[]   本次处理过程中题目加载失败（不存在/锁定）的标记，下标为字符串题目ID

$mo_now_problem[]      指向当前缓存的题目的引用

## 相关API

 - `function`mo_load_problems($start, $end, $tag = '')

加载从第$start个到第$end个题目（符合$tag的，如果不为空）到$mo_problem数组与$mo_problem_stat数组。

返回一个数组，里面存储被加载的题目的ID。

 - `function`mo_load_problem($pid)

加载ID为$pid的题目到$mo_problem数组与$mo_problem_stat数组。先尝试从缓存加载。

从数据库加载时会对extra反序列化。

如果本次过程加载过此题目则直接返回结果。

成功返回True并将$mo_now_problem指向该题目，失败返回False。

 - `function`mo_get_problem($pid, $category)

得到ID为$pid的题目的$category字段的信息。

如果ID为$pid的题目尚未加载，则自动调用mo_load_problem($pid)加载。

失败将返回NULL。

 - `function`mo_get_problem($category)

返回当前缓存的题目引用$mo_now_problem中$category字段的信息。

如果没有缓存或失败将返回NULL。

 - `function`mo_get_problem_id($pid = '-1')
 - `function`mo_get_problem_title($pid = '-1')
 - `function`mo_get_problem_description($pid = '-1')
 - `function`mo_get_problem_tag($pid = '-1')
 - `function`mo_get_problem_hash($pid = '-1')
 - `function`mo_get_problem_ver($pid = '-1')
 - `function`mo_get_problem_post_time($pid = '-1')
 - `function`mo_get_problem_time_limit($pid = '-1')
 - `function`mo_get_problem_memory_limit($pid = '-1')
 - `function`mo_get_problem_test_turn($pid = '-1')
 - `function`mo_get_problem_try($pid = '-1')
 - `function`mo_get_problem_solved($pid = '-1')
 - `function`mo_get_problem_submit($pid = '-1')
 - `function`mo_get_problem_ac($pid = '-1')

自动调用对应的mo_get_problem($category)或mo_get_problem($pid, $category)函数返回相应字段值。

如果$pid为-1，则返回当前缓存的题目引用$mo_now_problem中对应字段的值，如果缓存题目不存在，返回NULL。

**返回时会执行相应过滤器钩子**

 - `function`mo_get_problem_extra($piece)

返回当前缓存的题目引用$mo_now_problem中extra字段解序列后下标为$piece的值。

如果缓存题目不存在或无此下标，返回NULL。

  - `function`mo_get_problem_extra($pid, $piece)

返回ID为$pid的题目extra字段解序列后下标为$piece的值。

如果ID为$pid的题目尚未加载，自动加载。

如果失败，返回NULL。
