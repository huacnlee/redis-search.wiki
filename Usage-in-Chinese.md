## redis_search_index 参数说明

* title_field 用于搜索的字段，只能一个
* score_field 用于排序的字段，也是只能一个
* condition_fields 附加条件的字段，比如，可以把 sex 放进去，搜索的时候就可以选择只搜索男或女的
* ext_fields 是将一些需要放入搜索结果的字段存如索引（因为 redis-search 搜索是不通过数据库的）