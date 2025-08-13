.DEFAULT_GOAL := clean

.PHONY:fmt vet build run clean
fmt: 
		go fmt ./...

vet: fmt
		go vet ./...

build: vet 
		go build -o ex3

run: build
		./ex3
clean: run
		go clean -r