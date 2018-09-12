# Definition

Use sharing to support large numbers of fine-grained objects efficiently.

使用共享的方式，让一大群小规模对象能够有效地运行。

> 关于Flyweight模式，一言以蔽之就是，“通过尽量共享实例来避免new出实例”

# Participants

The classes and objects participating in this pattern are:

## Flyweight (轻量级)

- declares an interface through which flyweights can receive and act on extrinsic state.

## ConcreteFlyweight (共享对象)

- implements the Flyweight interface and adds storage for intrinsic state, if any. A ConcreteFlyweight object must be sharable. Any state it stores must be intrinsic, that is, it must be independent of the ConcreteFlyweight object's context.

## UnsharedConcreteFlyweight (非共享对象)

- not all Flyweight subclasses need to be shared. The Flyweight interface enables sharing, but it doesn't enforce it. It is common for UnsharedConcreteFlyweight objects to have ConcreteFlyweight objects as children at some level in the flyweight object structure (as the Row and Column classes have).

## FlyweightFactory (轻量级工厂)

- creates and manages flyweight objects
- ensures that flyweight are shared properly. When a client requests a flyweight, the FlyweightFactory objects assets an existing instance or creates one, if none exists.

## Client (请求者)

- maintains a reference to flyweight(s).
- computes or stores the extrinsic state of flyweight(s).

# Structure

```csharp
	public class FlyweightStructure : MonoBehaviour {
	
		void Start () {
            // Arbitrary extrinsic state(任意外部状态）
            int externalState = 22;

            FlyweightFactory factory = new FlyweightFactory();

            Flyweight fx = factory.GetFlyweight("X");
            fx.Operation(--externalState);

            Flyweight fy = factory.GetFlyweight("Y");
            fy.Operation(--externalState);

            Flyweight fz = factory.GetFlyweight("Z");
            fz.Operation(--externalState);

            UnsharedConcreteFlyweight uf = new UnsharedConcreteFlyweight();
            uf.Operation(--externalState);
        }
	}

    /// <summary>
    /// The 'Flyweight' class
    /// </summary>
    public class FlyweightFactory
    {
        private Hashtable _flyweights = new Hashtable();

        public FlyweightFactory()
        {
            _flyweights.Add("X",new ConcreteFlyweight());
            _flyweights.Add("Y", new ConcreteFlyweight());
            _flyweights.Add("Z", new ConcreteFlyweight());
        }

        public Flyweight GetFlyweight(string key)
        {
            return (Flyweight)_flyweights[key];
        }
    }

    /// <summary>
    /// The 'Flyweight' abstract class
    /// </summary>
    public abstract class Flyweight
    {
        public abstract void Operation(int externalState);
    }

    /// <summary>
    /// The 'ConcreteFlyweight' class
    /// </summary>
    public class ConcreteFlyweight : Flyweight
    {
        public override void Operation(int externalState)
        {
            Debug.Log("ConcreteFlyweight : " + externalState);
        }
    }

    /// <summary>
    /// The 'UnsharedConcreteFlyweight' class
    /// </summary>
    public class UnsharedConcreteFlyweight : Flyweight
    {
        public override void Operation(int externalState)
        {
            Debug.Log("UnsharedConcreteFlyweight : " + externalState);
        }
    }
```

# Summarize

## Benefit

## Defect

## Applicable Situations

## Compare