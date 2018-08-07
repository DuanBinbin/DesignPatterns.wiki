# Definition

Allow an object to alter its behavior  when its internal states changes.The object will appear to change its class.

允许一个对象在其内部状态改变时改变它的行为，对象看起来似乎修改了它的类。 

![img](https://images2015.cnblogs.com/blog/974944/201703/974944-20170312000549201-590592725.png) 

# Participants

## Context 

- defines the interface of interest to clients
- maintains an instance of a ConcreteState subclass that defines the current state.

## State 

- defines an interface for encapsulating the behavior associated with a particular state of the Context.

## Concrete State 

- each subclass implements a behavior associated with a state of Context

# Structure

```csharp
using UnityEngine;

namespace StateStructure
{
    public class StateStructure : MonoBehaviour
    {
        // Use this for initialization
        void Start()
        {
            Context context = new Context(new ConcreteStateA());
            context.Request();
           
            context.Request();
        }

    }

    /// <summary>
    /// Context角色 持有表示当前状态的ConcreteState角色。此外，它还定义了供外部调用者
    /// 使用State模式的接口（API)。
    /// </summary>
    public class Context
    {
        private State _state;

        public State State
        {
            get
            {
                return _state;
            }

            set
            {
                _state = value;
                Debug.Log(GetType() + ",State : " + _state.GetType().Name);
            }
        }

        public Context(State state)
        {
            _state = state;
        }

        public void Request()
        {
            _state.Handle(this);
        }
    }

    /// <summary>
    /// 表示状态，定义了根据不同状态进行不同处理的接口（API），
    /// 该接口（API）是那些处理内容依赖于状态的方法的集合。
    /// </summary>
    public abstract class State
    {
        public abstract void Handle(Context context);
    }

    /// <summary>
    /// 表示各个具体的状态，它实现了State接口。
    /// </summary>
    public class ConcreteStateA : State
    {
        public override void Handle(Context context)
        {
            context.State = new ConcreteStateA();
        }
    }
}
```

# Summarize

## Benefit

## Defect

## Applicable Situations