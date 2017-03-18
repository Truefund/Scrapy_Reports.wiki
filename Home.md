每个spider输出的字典格式：

` yield { `
`     'url': response.url,     #文章的url（这个在db里面作为唯一key）`
`     'crawler': cls.name,     #爬虫的代号`
`     'title': title,          #文章的名称`
`     'time_pub': timePub,     #文章发布时间（可读字符串）`
`     'time_stamp': timeStamp, #文章发布时间（timestamp秒数）`
`     'source': source,        #文章来源`
`     'author': author,        #文章作者`
`     'keyword': keyword,      #文章关键字`
`     'content': content       #文章全文`
` }`