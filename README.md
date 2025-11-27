go mod init <module-name>   # ex: go mod init hello - creates go.mod and turns folder into a Go module
go mod tidy                 # updates dependencies, removes unused ones, updates go.sum
go run .                    # runs the whole project (auto finds main.go)
go run main.go              # runs a specific file
