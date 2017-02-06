## Golang
- macOS

1. Install golang `$brew install go `

2. setup GOPATH `$ mkdir $HOME/.go`

3. Add this to your `.bashrc` or `.zshrc`
```sh
# go things
export GOPATH=$HOME/.go
export GOROOT=/usr/local/opt/go/libexec
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin
```
![Imgur](http://i.imgur.com/ILp505Q.png)

## Silk Installation

1. `$go get github.com/matryer/silk`

## Silk Usage

1. Change directory to working space
2. Run test by entering `silk -silk.url=http://localhost:9001/ YOUR_TEST_FILENAME.silk.md`
![Imgur](http://i.imgur.com/rDe2vyN.png)