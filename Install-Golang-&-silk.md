## Golang

- macOS

1. Install golang
```sh
$brew install go
```

2. setup GOPATH
```sh
$ mkdir $HOME/.go
```

3. Add this to your `.bashrc` or `.zshrc`
```sh
# go things
export GOPATH=$HOME/.go
export GOROOT=/usr/local/opt/go/libexec
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin
```

