### go调度
就是阐述M：P：N的原理
参考：https://tonybai.com/2020/03/21/illustrated-tales-of-go-runtime-scheduler/
### go struct能不能比较
答案：能：是因为指针可以比较==，不能：是因为实例比较==会报错
参考：https://studygolang.com/articles/27045
### go defer（for defer
其实考察的就是defer的顺序 先进后出  就是先定义的后执行
比如
```
package main

import "fmt"

func main() {
	for i:=0; i<10; i++ {
		defer func(i int) {
			fmt.Println("i is ", i)
		}(i)
	}
}
i is  9
i is  8
i is  7
i is  6
i is  5
i is  4
i is  3
i is  2
i is  1
i is  0

```
类似于栈
### select可以用于什么
select是UNIX系统提供的一个多路复用的系统api，Go语言借用多路复用的概念，提供了select关键字，用于监听多个通道(channel)。当监听的通道没有状态是可读或者可写，select是阻塞的。只要监听的通道中有一个状态是可读或者可写，则select不会阻塞，而是进入处理就绪通道的分支流程。如果监听的通道有多个可读或者可写，则select随机选取一个处理。
例如：
```
package main

import "fmt"

func main() {
	ch := make(chan int, 1)
	go func() {
		for {
			select {
			//0或者1是随机选择的
			case ch <- 0:
			case ch <- 1:
			}
		}
	}()

	for i:=0; i<3; i++ {
		fmt.Println(<-ch)
	}
}
0
0
1

```

### context包的用途
go中goroutine之间没有父子关系，都是被平行的调度，那多个goroutine之间如何协同工作 比如通信，同步，通知以及退出这四个方面成为了程序员的难题，那context包就是专门为了解决这些问题诞生的，在go1.7中就提供了context。
context主要提供两种功能，第一个就是退出通知 第二个就是元数据传递，它设计的目的就是跟踪goroutine的调用，在其内部维护一个调用树，并在这些调用树中传递通知和元数据。
具体实现原理可以查看Go语言核心编程 5.3章节

### go net http.client如何实现长连接
client的初始化需要transport连接池，而transport连接池在创建链接的时候用到DialContext，它里面通常需要关注Timeout和KeepAlive参数。前者表示建立Tcp链接超时时间；后者表示底层为了维持http keepalive状态 每隔多长时间发送Keep-Alive报文。Timeout通常设置为30s（网络环境良好），KeepAlive通常设置为30s(与IdleConnTimeout要对应)。

### 主协程如何等其余协程完再操作
1. 组等待：sync.WaitGroup
2. chan
3. 信号
4. 排斥锁 + 共享变量
5. 原子锁 + 共享变量

### map如何顺序读取
Golang中的map遍历的顺序是乱序的，那么要怎么实现map顺序输出呢？
可以再借助一个slice来存储key，slice中排好序，顺序读取slice中存储的key，取对应map中的值
```
package main

import (
	"sort"
	"fmt"
)

func main() {
	m := map[string]interface{} {
		"a1": 12,
		"a2": 13,
		"c1": "dasd",
		"d1": "d21",
		"b1": "dqw8e7",
	}
	var s []string
	for k, _ := range m {
		s = append(s, k)
	}
	sort.Strings(s)
	for i:=0; i<len(s); i++ {
		fmt.Println(i, s[i], m[s[i]])
	}

}

```
### slice len cap 扩容和共享
slice {
   uintptr,
   len,
   cap
}
共享：多个切片共享一个底层数组，其中一个切片的append操作会引发如下两种情况
1.append追加的元素没有超过底层数组的容量，此种append操作回直接操作共享的底层数组，如果其他切片有引用数组被覆盖的元素，则会导致其他切片的值也隐士的发生变化
2.append追加的元素超过底层数组的容量，此种操作回重新申请数组，并将原来的数组赋值到新数组中。
但是建议尽量避免多个切片共享底层数组，可以使用copy进行显示的复制

len永远小于等于cap

扩容：cap不超过1024 按翻倍扩容，超过1024按照1.25扩容 即比原来多1/4的空间 
如果append多个元素 比如s = append(s, 1,2,3,4,5) 且double后的容量不能容纳，直接使用预估的容量。比如原来scap=2  现在是7 7*4=28 roundupsize向上取整就是cap mem=32 所以cap数量就是capmem/type = 32/4=8
例如：
```
package main

import (
	"fmt"
	"unsafe"
)

func main() {
	x := 10
	fmt.Println(unsafe.Sizeof(x))  //系统是64为 默认int是8字节大小 
	
	
	s := []int{1,2}
	fmt.Println(unsafe.Sizeof(s))
	fmt.Println("cap of e before:",cap(s))  //2
	s = append(s, 1,2,3)
	fmt.Println("cap of e after:",cap(s)) //6
	fmt.Println(unsafe.Sizeof(s))

}
这里cap=5 5*8 = 40字节 根据对象表大小 最小是8字节，最大是32k roundupsize(40) = 48  所以新的cap=(48/sizeof(int)) = 48/8 = 6

```
参考：https://juejin.im/post/6844903812331732999  

### channel底层实现
参考：https://codeburst.io/diving-deep-into-the-golang-channels-549fd4ed21a8




