## Service

> Service 是核心库的一个功能，实现了一个简单的服务模式，每个服务内部拥有两个channel通道，一个接收通道，一个发送通道。

1. 注册服务：自定义Handler接口后，可以注册到服务的回调接口，当收到消息时，会通过反射原理响应对应的回调函数
2. 启动服务：启动后会开启一个Go协程来管理消息通道，不需要用户关心：高级用法
3. 调用服务：开发者可通过调用Call函数向当前服务发送消息

## Example

```go
import (
    "kada/server/core"
)

func main() {
    core.Regsiter("name", new(Handler))
    core.Start()

    if err := core.Call("name", "OnMessage", nil, nil); err != nil {
        return
    }
}
```