
這個系統的主要功能是拿來舉辦比賽。

目前有的功能：
- 舉辦比賽到資格賽的部分
- 計算團體賽的總分

# 開發環境
你需要把backend/config裡面的`db.yaml`和`session.yaml`的sample都複製一份本地使用的。

## 後端

後端開發環境可以用 container 開一個 DB 來連，不用把整個 app compose 起來。

用下面的指令可以創建一個 mysql db container:
```bash
docker run --name mysql-container -e MYSQL_ROOT_PASSWORD=password -e MYSQL_DATABASE=archery_website -e MYSQL_USER=user -e MYSQL_PASSWORD=password -p 3306:3306 -d mysql:latest
```

然後把你的`db.yaml`設定好：
```yaml
username: root
password: password
host: localhost # Windows 有可能要設定成127.0.0.1，不然有可能會連到docker VM的localhost。
port: 3306
database: archery_website
mode: dev # 目前只有是test的時候會有特殊效果
```

然後執行main.go就可以了。

## 前端

因為需要後端以及DB的存在，需要用docker把整個專案compose起來。
```bash
 docker compose -f .\docker-compose-dev.yml up --watch --build
```

目前沒有seeder，要測試畫面的話我們可以把之前比賽的資料重新塞到資料庫裏面，步驟如下：

1. 把資料複製進containter
```bash
docker cp .\backend\assets\testData\dummyData.sql archerywebsite-mysql-1:/tmp/dump.sql
```
2. 把資料塞進資料庫
```bash
docker exec -i archerywebsite-mysql-1 bash -c "mysql -u root -proot testdb < /tmp/dump.sql"
```

127.0.0.1:80可以看到畫面。

### 關於開發


從後端swagger生成的檔案可以生成方便API呼叫的TS classes，下面的指令要在專案的根目錄執行。
Windows:
```powershell
npx swagger-typescript-api -p .\backend\docs\swagger.json -o .\frontend\src\types\ --axios --module-name-first-tag
```
Linux or Mac:
```bach
npx swagger-typescript-api -p ./backend/docs/swagger.json -o ./frontend/src/types/ --axios --module-name-first-tag
```