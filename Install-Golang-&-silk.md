## การใช้งาน Golang
- Windows

1. ดาวน์โหลด Golang ที่ https://golang.org/dl/

2. การใช้งาน Golang จะต้องทำการตั้งค่า working space ก่อนการใช้งานทุกครั้ง<br>
ให้ทำการเปิด CMD และตั้งค่าด้วยทำสั่ง `set GOPATH=<Path to working space>`<br>
หรือทำการเพิ่ม Variable ใหม่ลงใน Environment Variables เพื่อตั้งเป็นค่าเริ่มต้นในการใช้งาน<br>
(กำหนดชื่อเป็น GOPATH ส่วน Value คือที่อยู่ไปยัง Working directory ที่ต้องการ)

    Working space คือพื้นที่ที่จะให้ Golang นั่นทำงาน เช่น การรันโค้ด เป็นต้น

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