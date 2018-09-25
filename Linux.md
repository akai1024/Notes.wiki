# 磁碟空間
1. df -k 以KB顯示磁碟空間
2. ncdu 方便的檢視工具

# 系統
1. htop 檢視系統運作狀況(cpu, ram...)
2. 檢視環境變數 env, set


# 指令
1. 改變.sh檔案為可執行(executable)
`chmod +x fileName.sh`

# 解壓縮.gz
1. gzip -d FileName.gz
2. gunzip FileName.gz

# 解壓縮.tar
1. 打包：tar cvf FileName.tar DirName
2. 解包：tar xvf FileName.tar

# 連線測試curl
1. GET 方法的請求沒什麼特殊的，直接在url 中放上數據就可以了
curl 127.0.0.1:8080/someServlet?someGetParam=test
2. POST 方法的話就需要使用-d
curl -d 'postParam=testPost' 127.0.0.1:8080/someServlet?someGetParam=test