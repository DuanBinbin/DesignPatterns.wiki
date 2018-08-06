# Definition

Define a one-to-many dependency between objects so that when one object change state,all its dependents are notified and updated automatically.

在对象之间定义一个一对多的连接方法，当一个对象变换状态时，其他关联的对象都会自动收到通知。

![img](https://images2015.cnblogs.com/blog/974944/201703/974944-20170312003935264-1674776615.png) 

> 思考：
>
> * 主题者、订阅者的角色
> * 如何建立订阅者与主题者的关系
> * 主题者发布信息是，如何通知所有订阅者

# Participants

The classes and objects participating in this pattern are:

## Subject (主题接口)

- 定义主题的接口
- 让观察者通过接口方法，来订阅、解除订阅主题。这些观察者在主题内部可使用泛型容器加以控制。
- 在主题者更新时，通知所有观察者

## ConcreteSubject 

- 实现主题者的接口
- 设置主题的内容及更新，当主题变化是，使用父类的通知方法告知所有的观察者

## Observer

- 定义观察者的接口
- 提供更新通知的方法，让主题可以通知更新

## ConcreteObserver 

- 实现观察者的接口
- 针对主题的更新，按需求向主题获取更新的状态
- stores state that should stay consistent with the subject's
- implements the Observer updating interface to keep its state consistent with the subject's

# Structure

```csharp
using System.Collections.Generic;
using UnityEngine;

namespace ObserverStructure
{
    public class ObserverStructure : MonoBehaviour
    {
        // Use this for initialization
        void Start()
        {
            ConcreteSubject subject = new ConcreteSubject();
            subject.Attach(new ConcreteObserver(subject, "X"));
            subject.Attach(new ConcreteObserver(subject, "Y"));
            subject.Attach(new ConcreteObserver(subject, "Z"));

            subject.SubjectState = "ABC";
            subject.Notify();

            subject.SubjectState = "EFG";
            subject.Notify();
        }
    }

    /// <summary>
    /// knows its observers.Any number of Observer objects may observe a subject
    /// provides an interface for attaching and detaching Observer objects.
    /// </summary>
    public abstract class Subject
    {
        private List<Observer> _observers = new List<Observer>();

        public void Attach(Observer observer)
        {
            _observers.Add(observer);
        }

        public void Detach(Observer observer)
        {
            _observers.Remove(observer);
        }

        public void Notify()
        {
            foreach (Observer item in _observers)
            {
                item.Update();
            }
        }
    }

    /// <summary>
    /// stores state of interest to ConcreteObserver
    /// sends a notification to its observers when its state changes
    /// </summary>
    public class ConcreteSubject : Subject
    {
        private string _subjectState;

        public string SubjectState
        {
            get
            {
                return _subjectState;
            }

            set
            {
                _subjectState = value;
            }
        }
    }

    /// <summary>
    /// defines an updating interface for objects that should be notified of changes in a subject.
    /// </summary>
    public abstract class Observer
    {
        public abstract void Update();
    }

    /// <summary>
    /// maintains a reference to a ConcreteSubject object
    /// stores state that should stay consistent with the subject's
    /// implements the Observer updating interface to keep its state consistent with the subject's
    /// </summary>
    public class ConcreteObserver : Observer
    {
        private string _name;
        private string _observerState;
        private ConcreteSubject _subject;

        public ConcreteObserver(ConcreteSubject subject,string name)
        {
            Subject = subject;
            _name = name;
        }

        public ConcreteSubject Subject
        {
            get
            {
                return _subject;
            }

            set
            {
                _subject = value;
            }
        }

        public override void Update()
        {
            _observerState = Subject.SubjectState;
            Debug.Log(GetType() + " , Observer " + _name + "'s new state is " + _observerState);
        }
    }
}
```

# Summarize

## Benefit

- 观察者模式可以实现表示层和数据逻辑层的分离，并定义了稳定的消息更新传递机制，抽象了更新接口，使得可以有各种各样不同的表示层作为具体观察者角色。
- 观察者模式在观察目标和观察者之间建立一个抽象的耦合。
- 观察者模式支持广播通信。
- 观察者模式符合“开闭原则”的要求。

## Defect

- 如果一个观察目标对象有很多直接和间接的观察者的话，将所有的观察者都通知到会花费很多时间。
- 如果在观察者和观察目标之间有循环依赖的话，观察目标会触发它们之间进行循环调用，可能导致系统崩溃。
- 观察者模式没有相应的机制让观察者知道所观察的目标对象是怎么发生变化的，而仅仅只是知道观察目标发生了变化。

## Applicable Situations

凡是涉及到一对一或者一对多的对象交互场景都可以使用观察者模式。