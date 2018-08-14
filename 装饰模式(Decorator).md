# Definition

Attach additional responsibilities to an object dynamically.Decorators provide a flexide alternative to subclassing for extending functionality.

动态地给一个对象添加一些额外的职责。就增加功能来说，装饰模式相比生成子类更为灵活。 

**GoF定义**

![结构图](https://images2015.cnblogs.com/blog/974944/201703/974944-20170312004529076-1685124665.png) 



# Participants

The classes and objects participating in this pattern are:

## Component (LibraryItem)

- defines the interface for objects that can have responsibilities added to them dynamically.

## ConcreteComponent (Book, Video)

- defines an object to which additional responsibilities can be attached.

## Decorator (Decorator)

- maintains a reference to a Component object and defines an interface that conforms to Component's interface.

## ConcreteDecorator (Borrowable)

- adds responsibilities to the component.

# Structure

```csharp
using UnityEngine;

namespace DecoratorStructure
{
	public class DecoratorStructure : MonoBehaviour {
	
		void Start () {
            // Create ConcreteComponent and two Decorators
            ConcreteComponent component = new ConcreteComponent();
            ConcreteDecoratorA decoratorA = new ConcreteDecoratorA();
            ConcreteDecoratorB decoratorB = new ConcreteDecoratorB();

            // Link decorators
            decoratorA.SetComponent(component);
            decoratorB.SetComponent(component);

            decoratorB.Operation();
		}
	}

    public abstract class Component
    {
        public abstract void Operation();
    }

    public class ConcreteComponent : Component
    {
        public override void Operation()
        {
            Debug.Log(" ConcreteComponent.Operation()");
        }
    }

    public abstract class Decorator : Component
    {
        protected Component m_component;

        public void SetComponent(Component component)
        {
            m_component = component;
        }

        public override void Operation()
        {
            if (m_component != null)
            {
                m_component.Operation();
            }
        }
    }

    public class ConcreteDecoratorA : Decorator
    {
        public override void Operation()
        {
            base.Operation();
            Debug.Log("ConcreteDecoratorA.Operation()");
        }
    }

    public class ConcreteDecoratorB : Decorator
    {
        public override void Operation()
        {
            base.Operation();
            AddBehavior();
            Debug.Log("ConcreteDecoratorB.Operation()");
        }

        private void AddBehavior()
        {
            Debug.Log("ConcreteDecoratorB.AddBehavior()");
        }
    }
}
```

# Summarize

## Benefit

## Defect

## Applicable Situations

## Compare