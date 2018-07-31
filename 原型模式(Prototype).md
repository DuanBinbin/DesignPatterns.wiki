# Definition

Specify the kind of objects to create using a prototypical instance,and create new objects by copying the prototype.

用原型示例指定创建对象的种类，并且通过拷贝这些原型创建新的对象。

# Participants

The classes and objects participating in this pattern are:

## Prototype (ColorPrototype)

- declares an interface for cloning itself

## ConcretePrototype (Color)

- implements an operation for cloning itself

## Client (ColorManager)

- creates a new object by asking a prototype to clone itself

# Structure

```csharp
using UnityEngine;

namespace PrototypeStructure
{
    public class PrototypeStructure : MonoBehaviour
    {
        // Use this for initialization
        void Start()
        {
            ConcretePrototypeA concretePrototypeA = new ConcretePrototypeA("A");
            ConcretePrototypeA _concretePrototypeA = (ConcretePrototypeA)concretePrototypeA.Clone();
            Debug.Log(GetType() + " --> ConcretePrototypeA id = " + _concretePrototypeA.Id);

            ConcretePrototypeB concretePrototypeB = new ConcretePrototypeB("B");
            ConcretePrototypeB _concretePrototypeB = (ConcretePrototypeB)concretePrototypeB.Clone();
            Debug.Log(GetType() + " --> ConcretePrototypeB id = " + _concretePrototypeB.Id);
        }
    }

    /// <summary>
    /// declares an interface for cloning itself
    /// </summary>
    public abstract class Prototype
    {

        private string id;

        public string Id
        {
            get
            {
                return id;
            }
        }

        public Prototype(string id)
        {
            this.id = id;
        }

        public abstract Prototype Clone();
    }

    /// <summary>
    /// implements an operation for cloning itself
    /// </summary>
    public class ConcretePrototypeA : Prototype
    {
        public ConcretePrototypeA(string id) : base(id)
        {

        }

        public override Prototype Clone()
        {
            return (Prototype)this.MemberwiseClone();
        }
    }

    /// <summary>
    /// implements an operation for cloning itself
    /// </summary>
    public class ConcretePrototypeB : Prototype
    {
        public ConcretePrototypeB(string id) : base(id)
        {
        }

        public override Prototype Clone()
        {
            return (Prototype)this.MemberwiseClone();
        }
    }
}
```

# Applicable Situations

