# 初次使用

下面实现了一个最简单的群复读机器人

```golang
import (
	"github.com/BaiMeow/SimpleBot/bot"
	"github.com/BaiMeow/SimpleBot/driver"
	"github.com/BaiMeow/SimpleBot/message"
	"log"
)

const addr = "ws://localhost:6700"
const token = ""

var b *bot.Bot

func main() {
	//创建一个机器人并将正向ws作为底层驱动
	b = bot.New(driver.NewWsDriver(addr, token))
	//添加事件处理函数，这里添加一个群消息处理函数
	b.Attach(&bot.GroupMsgHandler{
        //优先级，数值越大越先
		Priority: 1,
        //事件处理函数
		F:justReply,
	})
	b.Run()
	//这里bot已经在运行了，没什么要做的事情话就堵塞了吧
	select {}
}

//复读
func justReply(MsgID int32, GroupID int64, UserID int64, Msg message.Msg) bool {
	//将收到的消息发回去，实现复读
	if _, err := b.SendGroupMsg(GroupID, Msg); err != nil {
		log.Println(err)
	}
    //true是拦截消息，即不再让优先级比他低的消息处理函数处理消息
	return true
}
```
