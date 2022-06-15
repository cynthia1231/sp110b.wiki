# CRAWLER 網路爬蟲

## What's CRAWLER??
爬蟲 (Crawler)
```
從網路上抓資料的程式，可以抓取任何想要的資料，爬到的資料可以拿來分析、用在別的程式、train model...等。
```
## and...What's API
應用程式接口 Application Programming Interface(API) 
```
「一個 API 可以理解為一個窗口或接口，在窗口的外部使用者不需要理解內部的運作模式，只要能夠把資料餵進去，並且得到預期的資料就可以。」
通常 API 就是後端工程師規劃的，接著前端工程師再往 API 送請求，取得他們想要的資料。
```
## 實戰
`自己寫的`

#### 載入模組: pandas(爬蟲)、panel、matplotlib

```py
import pandas as pd
import panel as pn
import matplotlib.pyplot as plt
pn.extension('tabulator')
import hvplot.pandas
```

#### 抓取許可的API
```py
dfh = pd.read_json('https://lcitp.nqu.idv.tw/SunsolarWeb/ncku/api/.......')
```

#### 解析資料
```py
dfh.loc[0,:]
dfh.loc[:,"data"]
dfh.iloc[:,2].loc[0]
dfh.loc[0][2][13]["watts"]
```

#### 繪製圖表
`載入模組 plotly`
```py
import plotly.express as px
# creat database
data_test = pd.DataFrame(dfh.iloc[:,2].loc[0], columns=['hour','watts'])
# draw
fig = px.bar(data_test, x='hour', y='watts')
fig.update_layout(title="2022-05-31") 
fig.show()
```

![PLOT](https://github.com/Akoko95/sp110b/blob/master/newplot.png)



#### 目標
```
抓取動態資料,做出動態儀表板。持續努力中...
```


### References
`CRAWLER`

`https://www.cloudflare.com/zh-tw/learning/bots/what-is-a-web-crawler/`
`https://pala.tw/python-web-crawler/`
`https://github.com/jwlin/web-crawler-tutorial`
`https://linyencheng.github.io/2021/10/05/python-crawler/`
`https://github.com/thu-vu92/python-dashboard-panel`

`API`

`https://home.gamer.com.tw/artwork.php?sn=5318039`
`https://youtu.be/s7wmiS2mSXY`


`Plot`
`https://plotly.com/`

