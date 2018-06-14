This page record some issue , describe with picture or only code/text.

1. Cache function in Ocelot1.4.2 does very well, but in Ocelot 7.0.4 , when use cache like "FileCacheOptions": { "TtlSeconds":  20 }", the first request is OK, but then it will report error 500 if continue request.The ocelot window when error is as follow:
![ocelot window when cache error.png](https://raw.githubusercontent.com/yuchen1030/IssueList/master/IssueList/Images/ocelot%20window%20when%20cache%20error.png)