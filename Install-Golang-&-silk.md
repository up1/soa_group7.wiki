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
