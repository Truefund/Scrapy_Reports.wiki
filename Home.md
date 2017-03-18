## 每个spider输出的字典格式：

 yield {

     'url': response.url,     #文章的url（这个在db里面作为唯一key）`
     'crawler': cls.name,     #爬虫的代号`
     'title': title,          #文章的名称`
     'time_pub': timePub,     #文章发布时间（可读字符串）`
     'time_stamp': timeStamp, #文章发布时间（timestamp秒数）`
     'source': source,        #文章来源`
     'author': author,        #文章作者`
     'keyword': keyword,      #文章关键字`
     'content': content       #文章全文`
 }

## 工程命名规范
**工程名、类文件名、字典key、数据库column**：小写下划线分隔，time_pub

**类名、方法名、变量名**：首字母小写驼峰式，timePub

_原则上多个单词，父类别单词在前_