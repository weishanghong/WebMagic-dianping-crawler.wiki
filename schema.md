# crawler-webmagic

## 项目介绍

* [项目中文介绍手册](http://webmagic.io/docs/zh/)

## 项目组成

### 1. 核心jar包
- 1. webmagic-core 只包含爬虫基本模块和基本抽取器。
- 2. webmagic-extension 扩展模块，提供更方便编写爬虫的工具。包括注解格式定义爬虫、JSON、分布式等支持。

### 2. 外围功能
- 1. webmagic-samples 爬虫示例（使用老版本API，有失效或页面改版的可能导致错误），最新精选的示例在us.codecraft.webmagic.processor.example和us.codecraft.webmagic.example包下。
- 2. webmagic-scripts 爬虫规则脚本化，让开发者脱离Java语言，来进行简单、快速的开发，同时强调脚本的共享。
- 3. webmagic-selenium 模拟浏览器进行页面渲染的工具，WebMagic依赖Selenium进行动态页面的抓取。
- 4. webmagic-saxon XPath、XSLT的解析工具，WebMagic依赖Saxon来进行XPath2.0语法解析支持。

### 3. 编写爬虫
- 1. controller：Spider是爬虫启动的入口。在启动爬虫之前，需要使用一个PageProcessor创建一个Spider对象，然后使用run()进行启动。同时Spider的其他组件（Downloader、Scheduler、Pipeline）都可以通过set方法来进行设置，组件详情介绍参照[Spider配置](http://webmagic.io/docs/zh/posts/ch4-basic-page-processor/spider-config.html)。  
`Spider.create(new GithubRepoPageProcessor()).addUrl("https://github.com/java").thread(5).run()`
- 2. Processor：实现PageProcessor，分为三个部分，分别是爬虫的配置、页面元素的抽取和链接的发现。还可以使用注解的方式编写爬虫，具体实现参照[注解编写爬虫](http://webmagic.io/docs/zh/posts/ch5-annotation/)
    - 2.1 爬虫的配置：关于爬虫的配置，包括编码、抓取间隔、超时时间、重试次数等，也包括一些模拟的参数，例如UserAgent、cookie，以及代理的设置等，都可以通过set方法来进行设置，配置详情介绍参照[Site配置](http://webmagic.io/docs/zh/posts/ch4-basic-page-processor/spider-config.html)。  
`例如：Site site = Site.me().setRetryTimes(3).setSleepTime(1000)`
    - 2.2 页面元素的抽取
        - 2.2.1 XPath：详细介绍请看[XPath教程](http://www.w3school.com.cn/xpath/index.asp)，例如：page.getHtml().xpath("//h1[@class='entry-title public']/strong/a/text()")。
        - 2.2.2 CSS选择器：CSS选择器是与XPath类似的语言，详细介绍请看[css选择器教程](http://www.w3school.com.cn/cssref/css_selectors.asp)  
`例如：$('h1.entry-title')`
        - 2.2.3 正则表达式：通用的文本抽取语言，详细介绍请看[正则表达式教程](http://www.runoob.com/regexp/regexp-syntax.html)  
`page.addTargetRequests(page.getHtml().links().regex("(https://github\\.com/\\w+/\\w+)").all())`
        - 2.2.4 JsonPath：JsonPath是于XPath很类似的一个语言，它用于从Json中快速定位一条内容，格式参考[JsonPath](https://code.google.com/p/json-path/)。
    - 2.3 链接的发现：  
`page.addTargetRequests(page.getHtml().links().regex("(https://github\\.com/\\w+/\\w+)").all())`  
&emsp;&emsp;这段代码的分为两部分：  
`page.getHtml().links().regex("(https://github\\.com/\\w+/\\w+)").all()`用于获取所有满足"(https:/ /github\.com/\w+/\w+)"这个正则表达式的链接  
`page.addTargetRequests()`将这些链接加入到待抓取的队列中去。

```
注意：
    因为对mongoDBPipeline做了统一封装，所以入mongoDB库需注意以下两点：
    1. 一个processor处理一类数据，并且指定type，规则为：collection#查询标识#标识的字段类型(mongo对字段类型查询很严格) 
    2. page.putField(type, 数据)，type即为上一条中type，并且数据封装为JSONArray
```
- 3. Scheduler：对待抓取的所有url进行管理，默认使用HashSetDuplicateRemover去重；若待抓取的url特别多（一般情况量>1000万）使用BloomFilterDuplicateRemover去重，占用内存较小，但是可能会漏抓页面，因为要事先预计数量。内置的几个常用的Scheduler，具体参照[Scheduler使用和定制](http://webmagic.io/docs/zh/posts/ch6-custom-componenet/scheduler.html)    
- 4. Pipeline：实现Pipeline,用于保存抓取数据，分离出来的原因：    
 1. 为了模块分离。“页面抽取”和“后处理、持久化”是爬虫的两个阶段，将其分离开来，一个是代码结构比较清晰，另一个是以后也可能将其处理过程分开，分开在独立的线程以至于不同的机器执行。
 2. Pipeline的功能比较固定，更容易做成通用组件。每个页面的抽取方式千变万化，但是后续处理方式则比较固定，例如保存到文件、保存到数据库这种操作，这些对所有页面都是通用的。  
&emsp;&emsp;webmagic已提供的pipeline有：ConsolePipeline(输出结果到控制台)、FilePipeline(保存结果到文件)、JsonFilePipeline(JSON格式保存结果到文件)、ConsolePageModelPipeline((注解模式)输出结果到控制台)、FilePageModelPipeline((注解模式)保存结果到文件)、JsonFilePageModelPipeline((注解模式)JSON格式保存结果到文件)，目前项目中已封装好MongoDBPipeline(保存结果到mongodb中)通用组件，如需持久化到别的数据库中，需封装对应的通用组件。

### 4. 项目部署注意事项  
* 1. file-cache-queue文件夹下为对应Spider中配置使用了FileCacheQueueScheduler管理url目录，若已配置使用需在此文件夹下新建对应的queue文件夹用于存储管理url，会建立.urls.txt和.cursor.txt两个文件，便于进程中断重新启动做重复抓取，会从上次停止的url开始继续抓取，反之则无需care。

### 5. 具体实例
* [使用webmagic抓取点评数据](https://github.com/weishanghong/WebMagic-dianping-crawler/wiki/dianping)