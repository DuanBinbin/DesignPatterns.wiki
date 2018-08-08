# Definition

Encapsulate a request as an object, thereby letting you parameterize clients with different requests, queue or log requests, and support undoable operations.  

将请求封装成为对象，让你可以将客户端的不同请求参数化，并配合队列、记录、复原等方法来执行请求的操作。

![img](https://images2015.cnblogs.com/blog/974944/201703/974944-20170312003640686-898280015.png) 

# Participants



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

## Defect

## Applicable Situations