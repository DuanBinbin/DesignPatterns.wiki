# Definition

Encapsulate a request as an object, thereby letting you parameterize clients with different requests, queue or log requests, and support undoable operations.  

将请求封装成为对象，让你可以将客户端的不同请求参数化，并配合队列、记录、复原等方法来执行请求的操作。

**GoF定义**

将一个请求封装为一个对象，从而使你可用不同的请求对客户端进行参数化

![img](https://images2015.cnblogs.com/blog/974944/201703/974944-20170312003640686-898280015.png) 

# Participants

* Command（命令）

负责定义命令的接口

* ConcreteCommand（具体命令）

负责实现Command角色中定义的接口

* Receiver（接收者）

Receiver角色是Command角色执行命令是的对象。也可以称其为命令接收者

* Client （请求者）

Client 角色负责生成ConcreteCommand角色并分配Receiver角色。

* Invoker（发动者）

Invoker 角色是开始执行命令的角色，它会调用在Command角色中定义的接口。

# Structure

```csharp
using UnityEngine;

namespace CommandStructure
{
	public class CommandStructure : MonoBehaviour {
	
		void Start () {
            // create receiver,command and invoker
            Receiver receiver = new Receiver();
            Command command = new ConcreteCommand(receiver);
            Invoker invoker = new Invoker();

            invoker.SetCommand(command);
            invoker.ExecuteCommand();            	
		}
	}

    public abstract class Command
    {
        protected Receiver m_receiver;

        public Command(Receiver theReceiver)
        {
            m_receiver = theReceiver;
        }

        public abstract void Execute();
    }

    public class ConcreteCommand : Command
    {
        public ConcreteCommand(Receiver theReceiver) : base(theReceiver) { }

        public override void Execute()
        {
            m_receiver.Action();
        }
    }

    public class Receiver
    {
        public void Action()
        {
            Debug.Log("Called Receiver.Action()");
        }
    }

    public class Invoker
    {
        private Command _command;

        public void SetCommand(Command command)
        {
            _command = command;
        }

        public void ExecuteCommand()
        {
            _command.Execute();
        }
    }
}
```



# Summarize

## Benefit

* 容易地设计一个命令队列
* 在需要的情况下，比较容易地将命令记入日志
* 允许接受请求的一方决定是否要回绝请求
* 容易对请求撤销或者重做
* 加入新的命令类不影响其他的类
* 把请求一个操作的对象与知道怎么执行一个操作的对象分割开

## Defect

## Applicable Situations

* 命令模式很适合实现诸撤销、重做、回放，时间倒流之类的功能
* 基于命令模式实现录像与回放等功能，也就是执行并解析一系列预录制的序列化后的各玩家操作的有序命令集合