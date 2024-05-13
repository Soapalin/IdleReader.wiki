# Get pre-built binaries
Head to the latest release page and download the version suitable for your platform. 

You will only need to double click the file downloaded to run the game.

# Build your own binaries

```
$ git clone https://github.com/Soapalin/IdleReader.git
$ cd IdleReader
$ go build .
```

`go build . ` should build the binaries that are compatible with your current system. If you want to target specific platform, read this <a href="https://stackoverflow.com/questions/12168873/cross-compile-go-on-osx">StackOverflow thread</a>.
