# Definition

Convert the interface of a class into another interface clients expect.Adatper lets classes work together that couldn't otherwise because of incompatible interfaces.

将一个类的接口转换成客户希望的另外一个接口。适配器模式使得原本由于接口不兼容而不能一起工作的那些类可以一起工作。 

**GoF定义**

将一个类的接口转换成为客户端期待的类接口。适配器模式让原本接口不兼容的类能一起合作。

![img](https://images2015.cnblogs.com/blog/974944/201703/974944-20170312004621482-766902394.png) 

# Participants

The classes and objects participating in this pattern are:

## Target (ChemicalCompound)

- defines the domain-specific interface that Client uses.

## Adapter (Compound)

- adapts the interface Adaptee to the Target interface.

## Adaptee (ChemicalDatabank)

- defines an existing interface that needs adapting.

## Client (AdapterApp)

- collaborates with objects conforming to the Target interface.

# Structure

```csharp
using UnityEngine;

namespace AdapterStructure
{
	public class AdapterStructure : MonoBehaviour {
	
		void Start () {
            Target target = new Adapter();
            target.Request();
		}   
	}

    public class Target
    {
        public virtual void Request()
        {
            Debug.Log("Called Target Request()");
        }
    }

    public class Adapter : Target
    {
        private Adaptee _adaptee = new Adaptee();

        public override void Request()
        {
            _adaptee.SpecificRequest();
        }
    }

    public class Adaptee
    {
        public void SpecificRequest()
        {
            Debug.Log("Called Adaptee SpecificRequest()");
        }
    }
}
```

# Summarize

## Benefit

## Defect

## Applicable Situations

## Compare