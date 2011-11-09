redis-search 是一款基于 Redis 的高效搜索组件

## 特点

* 实时更新搜索索引
* 高效
* 分词搜索和逐字匹配搜索
* 支持 ActiveRecord 和 Mongoid 
* 暂时只能用一个字段做为排序条件
* 中文同音词，汉语拼音搜索支持
* 可以用一些简单的附加条件组合搜索

## 环境需求

* Ruby, Rails
* ORM 支持 ActiveRecord 和 Mongoid
* Redis 2.2+

## 安装

修改 Gemfile
```
gem 'redis','>= 2.1.1'
gem 'chinese_pinyin', '0.4.1'
gem 'rmmseg-cpp-huacnlee', '0.2.9'
gem 'redis-namespace','~> 1.1.0'
gem 'redis-search', '0.6.3'
```

`bundle install`

## 配置 redis-search

新建一个文件 
config/initializes/redis_search.rb

```
require "redis"
require "redis-namespace"
require "redis-search"
# 别忘了加命名空间，以免和其他项目冲突
redis = Redis.new(:host => "127.0.0.1",:port => "6379")
# We suggest you use a special db in Redis, when you need to clear all data, you can use flushdb command to clear them.
redis.select(3)
# 别忘了更改命名空间，以免和其他项目冲突
redis = Redis::Namespace.new("your_app_name:redis_search", :redis => redis)
Redis::Search.configure do |config|
  config.redis = redis
  # 逐字匹配场景最长的字符，此处是个阀值，越短越好，但一定要更具实际数据的长度来设置，比如，用于用户昵称搜索，最长的昵称才20个字符，那就没必要设置超过20,但是如果还需要搜索地名，而最长的地名有50,那这里就需要设置至少50
  config.complete_max_length = 100
  # 是否开启拼音搜索
  config.pinyin_match = true
end
```



## redis_search_index 参数说明

* title_field 用于搜索的字段，只能一个
* score_field 用于排序的字段，也是只能一个
* condition_fields 附加条件的字段，比如，可以把 sex 放进去，搜索的时候就可以选择只搜索男或女的
* ext_fields 是将一些需要放入搜索结果的字段存如索引（因为 redis-search 搜索是不通过数据库的）