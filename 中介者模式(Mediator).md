# Definition

Define an object that encapsulates how a set  of objects interact.Mediator promotes loose coupling by keeping objects from referring to each other explicitly,and it lets you vary their interaction independently.

定义一个接口用来封装一群对象的互动行为。中介者通过移除对象之间的引用，来减少它们之间的耦合度，并且能改变它们之间的互动独立性。

> 

# Participants

The classes and objects participating in this pattern are:

## Mediator(仲裁者、中介者)

- Mediator角色负责定义与Colleague角色进行通信和做出决定的接口(API)

## ConcreteMediator(具体的仲裁者、中介者)

* ConcreteMediator 角色负责实现Mediator角色的接口(API)，负责实际做出决定。

## Colleague(同事)

- Colleague角色负责定义与Mediator角色进行通信的接口(API)。

## ConcreteColleagueX(具体的同事)

* ConcreteColleague 角色负责实现Colleague角色的接口(API)。



# Structure

```csharp
using UnityEngine;

namespace MediatorStructure
{
	public class MediatorStructure : MonoBehaviour {
	
		void Start () {

            ConcreteMediator mediator = new ConcreteMediator();

            ConcreteColleague1 colleague1 = new ConcreteColleague1(mediator);
            ConcreteColleague2 colleague2 = new ConcreteColleague2(mediator);

            mediator.Colleague1 = colleague1;
            mediator.Colleague2 = colleague2;

            colleague1.Send("How are you");
            colleague2.Send("Fine, thanks");
		}
	}

    public abstract class Mediator
    {
        public abstract void Send(string message, Colleague colleague);
    }

    public class ConcreteMediator : Mediator
    {
        private ConcreteColleague1 _colleague1;
        private ConcreteColleague2 _colleague2;

        public ConcreteColleague1 Colleague1
        {
            set
            {
                _colleague1 = value;
            }
        }

        public ConcreteColleague2 Colleague2
        {
            set
            {
                _colleague2 = value;
            }
        }

        public override void Send(string message, Colleague colleague)
        {
            if (colleague == _colleague1)
            {
                _colleague2.Notify(message);
            }
            else
            {
                _colleague1.Notify(message);
            }
        }
    }

    public abstract class Colleague
    {
        protected Mediator m_mediator;

        public Colleague(Mediator mediator)
        {
            m_mediator = mediator;
        }
    }

    public class ConcreteColleague1 : Colleague
    {
        public ConcreteColleague1(Mediator mediator) : base(mediator)
        {
        }

        public void Send(string message)
        {
            m_mediator.Send(message, this);
        }

        public void Notify(string message)
        {
            Debug.Log("ConcreteColleague1 gets message : " + message);
        }
    }

    public class ConcreteColleague2 : Colleague
    {
        public ConcreteColleague2(Mediator mediator) : base(mediator)
        {
        }

        public void Send(string message)
        {
            m_mediator.Send(message, this);
        }

        public void Notify(string message)
        {
            Debug.Log("ConcreteColleague2 gets message : " + message);
        }
    }
}
```

# Summarize

## Benefit

## Defect

## Applicable Situations

## Compare

* Facede 模式

在Mediator模式中，Mediator角色与Colleague角色进行交互。而在Facade模式中，Facade角色单方面地使用角色来对外提供高层接口(API)。因此，可以说Mediator模式是双向的，而Facade模式是单向的。

* Observer 模式

有时会使用Observer模式来实现Mediator角色与Colleague 角色之间的通信。