.DEFAULT_GOAL := clean

.PHONY:fmt vet build run clean
fmt: 
		go fmt ./...

vet: fmt
		go vet ./...

build: vet 
		go build -o ex1

run: build
		./ex1
clean: run
		go clean -r