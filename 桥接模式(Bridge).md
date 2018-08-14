# Definition

Decouple an abstraction from its implemention so that the two can vary independently.

将抽象和实现解耦，使得两者可以独立地变化。

**GoF定义**

![img](https://images2015.cnblogs.com/blog/974944/201703/974944-20170312001409357-1372042155.png) 

# Participants

The classes and objects participating in this pattern are:

## Abstraction (BusinessObject)

- defines the abstraction's interface.
- maintains a reference to an object of type Implementor.

## RefinedAbstraction (CustomersBusinessObject)

- extends the interface defined by Abstraction.

## Implementor (DataObject)

- defines the interface for implementation classes. This interface doesn't have to correspond exactly to Abstraction's interface; in fact the two interfaces can be quite different. Typically the Implementation interface provides only primitive operations, and Abstraction defines higher-level operations based on these primitives.

## ConcreteImplementor (CustomersDataObject)

- implements the Implementor interface and defines its concrete implementation.

# Structure

```csharp
using UnityEngine;

namespace BridgeStructure
{
	public class BridgeStructure : MonoBehaviour {
	
		void Start () {
            Abstraction ab = new Abstraction();

            // Set implemention and call
            ab.Implementor = new ConcreteImplementorA();
            ab.Operation();

            // Change implemention and call
            ab.Implementor = new ConcreteImplementorB();
            ab.Operation();
		}
	}

    public class Abstraction
    {
        protected Implementor m_implementor;

        public Implementor Implementor
        {
            set
            {
                m_implementor = value;
            }
        }

        public virtual void Operation()
        {
            m_implementor.Operation();
        }
    }

    public abstract class Implementor
    {
        public abstract void Operation();
    }

    public class RefinedAbstraction :Abstraction
    {
        public override void Operation()
        {
            m_implementor.Operation();
        }
    }

    public class ConcreteImplementorA : Implementor
    {
        public override void Operation()
        {
            Debug.Log("ConcreteImplementorA.Operation()");
        }
    }

    public class ConcreteImplementorB : Implementor
    {
        public override void Operation()
        {
            Debug.Log("ConcreteImplementorB.Operation()");
        }
    }
}
```

# Summarize

## Benefit

## Defect

## Applicable Situations

## Compare