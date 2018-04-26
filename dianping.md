# 点评网 m.dianping.com

## 目录 

* [抓取城市业态及店铺详情](http://git.weiresearch.com/common/crawler-webmagic/wikis/dianping)

## 详情

### 1. 抓取城市业态及店铺
#### 功能说明
根据城市id获取所有一级、二级业态分类，封装所有业态组合的url抓取店铺详情（无经纬度），遍历所抓取的店铺更新获取经纬度及地址
#### 请求说明
- 请求地址：http://localhost:8010/crawler/dianping/fetch
- 请求方式：GET 异步请求
- 请求参数：cityId：城市id（对应点评网的城市id，已在DianpingCityRegionProcessor中定义了热门城市map）
- 请求示例：http://localhost:8010/crawler/dianping/fetch?cityId=1

#### 代码说明
- web代码  
	com.weiresearch.controller.DianpingController  
	逻辑：1.根据城市id获取城市下所有一级、二级业态及商区信息入库city。  
	         2.封装组合所有区域及业态url，抓取相应的店铺列表信息（无经纬度）入库shop。  
	         3.遍历该城市下所抓取的店铺url，请求获取经纬度及详细地址，更新shop。  