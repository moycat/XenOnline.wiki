## 提交相关的数据库表

 - mo_judge_solution：所有提交的储存表
 - mo_stat_user：用户的提交统计

## 提交属性

### \`mo_judge_solution\`

 - `id`             [主键]提交唯一编号，即使提交被删除也不会重复使用
 - `pid`            [索引]此提交对应的题目编号
 - `uid`            [索引]提交此Solution的用户ID
 - `client`         评测此提交的评测机ID
 - `code`           提交的代码，采用base64编码储存
 - `post_time`      用户提交的时间
 - `state`          [索引]此提交的状态（参见[编码说明](https://github.com/moycat/MoyOJ/wiki/%E7%BC%96%E7%A0%81%E8%AF%B4%E6%98%8E)）
 - `language`       提交使用的语言（参见[编码说明](https://github.com/moycat/MoyOJ/wiki/%E7%BC%96%E7%A0%81%E8%AF%B4%E6%98%8E)）
 - `code_length`    代码编码前使用的字节数
 - `used_time`      运行过程中耗时最多的测试数据的时间（ms）
 - `used_memory`    运行过程中占用内存最多的测试数据的使用内存（KiB）
 - `detail`         如果发生了编译错误，错误详情保存在此处
 - `detail_result`  每组测试数据的评测结果，以空格分隔（参见[编码说明](https://github.com/moycat/MoyOJ/wiki/%E7%BC%96%E7%A0%81%E8%AF%B4%E6%98%8E)）
 - `detail_time`    每组测试数据消耗的时间（ms），以空格分隔
 - `detail_memory`  每组测试数据占用的内存（KiB），以空格分隔

## 相关全局变量

$mo_solution[] 储存已读取的提交数据，下标为字符串提交ID

$mo_solution_failed[] 本次处理过程中提交加载失败（不存在）的标记，下标为字符串提交ID

$mo_now_solution[] 指向当前缓存的提交的引用

## 相关API

 - `function`mo_load_solutions($start, $end, $pid = 'all', $uid = 'all', $state = 'all')

加载从第$start个到第$end个提交（符合其他条件的，如果不为'all'）到$mo_solution数组。

返回一个数组，里面存储被加载的提交的ID。

 - `function`mo_load_solution($sid)

加载ID为$sid的提交到$mo_solution数组。先尝试从缓存加载。

从数据库加载时**不会**对code反序列化。

如果本次过程加载过此提交则直接返回结果。

成功返回True并将$mo_now_solution指向该题目，失败返回False。

 - `function`mo_get_solution($sid, $category)

得到ID为$sid的提交的$category字段的信息。

如果ID为$sid的提交尚未加载，则自动调用mo_load_solution($sid)加载。

失败将返回NULL。

 - `function`mo_get_solution($category)

返回当前缓存的提交引用$mo_now_solution中$category字段的信息。

如果没有缓存或失败将返回NULL。

 - `function`mo_get_solution_id($sid = '-1')
 - `function`mo_get_solution_pid($sid = '-1')
 - `function`mo_get_solution_uid($sid = '-1')
 - `function`mo_get_solution_client($sid = '-1')
 - `function`mo_get_solution_code($sid = '-1')
 - `function`mo_get_solution_post_time($sid = '-1')
 - `function`mo_get_solution_state($sid = '-1')
 - `function`mo_get_solution_language($sid = '-1')
 - `function`mo_get_solution_code_length($sid = '-1')
 - `function`mo_get_solution_used_time($sid = '-1')
 - `function`mo_get_solution_used_memory($sid = '-1')
 - `function`mo_get_solution_detail($sid = '-1')
 - `function`mo_get_solution_detail_result($sid = '-1')
 - `function`mo_get_solution_detail_time($sid = '-1')
 - `function`mo_get_solution_detail_memory($sid = '-1')

自动调用对应的mo_get_solution($pid)函数返回相应字段值。

如果$sid为-1，则返回当前缓存的题目引用$mo_now_solution中对应字段的值，如果缓存提交不存在，返回NULL。

**返回时会执行相应过滤器钩子**

 - `function`mo_add_new_solution($pid, $lang, $post, $uid = 0)

添加一份评测。添加后将立即推送至服务端，进行下一步推送。

$pid为题目ID，$lang为语言编号，$post为代码原文，$uid为用户ID（未指定时自动获得当前用户ID）。

成功时返回新添加提交的ID，失败时返回False。

**本函数不会对传入值做任何检测，检测&过滤请在主题中完成。**

 - `function`mo_state($state, $short = false, $with_label = true)

自动判断返回$state代表的提交状态。

$short为真时返回缩写。$with_label为真时返回带label的版本。

 - `function`mo_state_r($state)

返回响应式的带label的$state代表的提交状态。

 - `function`mo_lang($lang, $code = true)

返回$lang代表的语言种类。

$code为真时返回带code的版本。
