redis-search 是一款基于 Redis 的高效搜索组件

## 特点

* 实时更新搜索索引
* 高效
* 分词搜索和逐字匹配搜索
* 支持 ActiveRecord 和 Mongoid 
* 暂时只能用一个字段做为排序条件
* 中文同音词，汉语拼音搜索支持
* 可以用一些简单的附加条件组合搜索

## redis_search_index 参数说明

* title_field 用于搜索的字段，只能一个
* score_field 用于排序的字段，也是只能一个
* condition_fields 附加条件的字段，比如，可以把 sex 放进去，搜索的时候就可以选择只搜索男或女的
* ext_fields 是将一些需要放入搜索结果的字段存如索引（因为 redis-search 搜索是不通过数据库的）