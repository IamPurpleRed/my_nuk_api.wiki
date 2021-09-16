### v0.4.5-beta (2021/09/16):
- 修正並改善/api/grades爬蟲語法

### v0.4.4-beta (2021/09/15):
- issue #2 所有項目修正完畢

### v0.4.3-beta (2021/09/14):
- /verification臨時修正json傳送內容

### v0.4.2-beta (2021/09/14):
- 此版本之後將不會再新增/修改任何E平台1.0相關程式碼，詳情請見 issue #3
- 以下兩個路由request方法將從GET變成POST
  - /api/courses
  - /api/grades
- 新增API功能：
  - /api/courses新增channel 1路由
  - /verification新增channel 2，用來取得教務系統的sessionID
- 持續改良程式碼，刪除不必要的變數

### v0.4.1-beta (2021/09/11):
- 修正/api/courses路由回傳的json格式漏掉status參數，此漏洞將導致my_nuk應用程式不好判斷爬蟲是否正常運行

### v0.4-beta (2021/09/08):
- 新增API功能：取得當前學期的所有課程(/api/courses)
  - 已完成E平台1.0通道(channel 2)
  - 因為E平台1.0的速率大幅影響爬蟲效率，因此沒有爬取授課教授
  - 未來預期再開通2個通道(channel 1: 選課系統 & channel 3: E平台3.0)
- 新增網頁：使用者能查看當前學期的所有課程(/user/courses)
  - 透過接收API的json格式，再渲染成網頁
  - 目前無法顯示教授名字，因為目前只開通channel 2

### v0.3-beta (2021/09/05):
- 新增API功能：取得E平台1.0指定課程的所有講義網址(/api/elearning1/handouts)

### v0.2.1-beta (2021/09/04):
- 修正/api/elearning1/href路由的爬蟲語法，此漏洞將導致API回傳的結果均為fail
  
### v0.2-beta (2021/09/03):
- 新增API功能：取得E平台1.0每個課程的網址(/api/elearning1/href)

### v0.1.2-beta (2021/09/01):
- /verification 現在使用POST方法取得

### v0.1.1-beta (2021/08/28):
- enable CORS(跨來源資源共享)

### v0.1-beta (2021/08/25):
- 新增驗證登入路由(/verification)
- 登入路由完成通道1(預計會有3個驗證通道)
- 首次部署至Heroku