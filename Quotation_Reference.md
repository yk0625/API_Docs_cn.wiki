行情API
GET /api/v1/allTicker 获取全行情
请求参数: (无)

响应数据:

{
	"btc2usd" : {
	     "ask":"33.16",
	     "bid":"33.15",
	     "change":"0.001",
	     "high":"34.15",
	     "idxAvg":"6353.00000000",
	     "last":"33.15",
	     "low":"32.05",
             "name":"BTC",
	     "timestamp":1526578798,
	     "volume":"10532696.39199642"
	}
	//更多币对的行情
}
返回数据说明：

	ask : 卖一价
	bid:买一价
	change:涨跌幅
	high:最高价
	idxAvg:指数均价
	last:最新成交价
	low:最低价
	name:币种名称
	timestamp:时间戳
	volume:24小时成交量(张)
请求响应示例:

/* GET /api/v1/allTicker */
"btc2usd" : {
        "ask":"33.16",
        "bid":"33.15",
        "change":"0.001",
        "high":"34.15",
        "idxAvg":"6353.00000000",
        "last":"33.15",
        "low":"32.05",
        "name":"BTC",
        "timestamp":1526578798,
        "volume":"10532696.39199642"
    }
GET /api/v1/ticker 获取实时行情