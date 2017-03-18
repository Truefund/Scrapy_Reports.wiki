每个spider输出的字典格式：

yield { 'url': response.url, 'crawler': cls.name, 'title': title, 'time_pub': timePub, 'time_stamp': timeStamp, 'source': source, 'author': author, 'keyword': keyword, 'content': content }