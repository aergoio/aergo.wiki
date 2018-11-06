## Mac OS

1. If you haven't already, install [homebrew](https://brew.sh/)
2. Install go, glide, cmake and (optionally) protobuf
```shell
brew install go
brew install glide
brew install cmake
go get -u github.com/golang/protobuf/protoc-gen-go
```
3. Install aergo
```shell
go get -d github.com/aergoio/aergo
cd `go env GOPATH`/src/github.com/aergoio/aergo
cmake .
make
```
4. Run server
```shell
./bin/aergosvr
```