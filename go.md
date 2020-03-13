# 基础
* 1, GOROOT要直到Go安装路径
* 2，GOPATH要直到go的ws/src
* 3, github.com在/src下
# 下载依赖
* 1，要用go mod init 生产go.mod
* 2, go build -ldflags "-s -w"  -o ptn.exe 要 在main.go路径执行
* 3，执行中会自动下载依赖（在GoPath下Go Mod不会自动开启，无法自动下载依赖，需要执行set GO111MODULE=on）

# env设置
* go env -w GOPROXY=http://xxx.com/qiniu-go,direct
* 注意：go env -w中的-w需要go版本大于1.13，否则抛出“flag provided but not defined: -w”