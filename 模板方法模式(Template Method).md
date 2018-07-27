# Definition

Define the skeleton of an algorithm in an operation,deferring some steps to subclasses. Template Method lets subclasses redefine certain steps of an algorithm without changing the algorithm's structure.

定义一个操作算法的框架，而将一些具体步骤延迟到子类中。使得子类可以不改变一个算法的结构即可重定义该算法的某些特定步骤。

![img](https://images2015.cnblogs.com/blog/974944/201703/974944-20170312002727467-1777205191.png) 

![img](https://images2015.cnblogs.com/blog/974944/201702/974944-20170227175135313-521892831.png) 

# Participants

The classes and objects participating in this pattern are: 

## AbstractClass (DataObject)

- defines abstract primitive operations that concrete subclasses define to implement steps of an algorithm
- implements a template method defining the skeleton of an algorithm. The template method calls primitive operations as well as operations defined in AbstractClass or those of other objects.

## ConcreteClass (CustomerDataObject)

- implements the primitive operations or carry out subclass-specific steps of the algorithm

# Structure

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class TemplateMethodStructure : MonoBehaviour {

	// Use this for initialization
	void Start () {
        AbstractClass aA = new ConcreteClassA();
        aA.TemplateMethod();

        AbstractClass aB = new ConcreteClassB();
        aB.TemplateMethod();
	}
}

/// <summary>
/// 定义完整算法的各个步骤及执行顺序
/// </summary>
public abstract class AbstractClass
{
    public abstract void PrimitiveOperation1();
    public abstract void PrimitiveOperation2();

    public void TemplateMethod()
    {
        PrimitiveOperation1();
        PrimitiveOperation2();
        Debug.Log(GetType() + "TemplateMethod");
    }
}

/// <summary>
/// 具体实现A
/// </summary>
public class ConcreteClassA : AbstractClass
{
    public override void PrimitiveOperation1()
    {
        Debug.Log(GetType() + "ConcreteClassA.PrimitiveOperation1()");
    }

    public override void PrimitiveOperation2()
    {
        Debug.Log(GetType() + "ConcreteClassA.PrimitiveOperation2()");
    }
}

/// <summary>
/// 具体实现B
/// </summary>
public class ConcreteClassB : AbstractClass
{
    public override void PrimitiveOperation1()
    {
        Debug.Log(GetType() + "ConcreteClassB.PrimitiveOperation1()");
    }

    public override void PrimitiveOperation2()
    {
        Debug.Log(GetType() + "ConcreteClassB.PrimitiveOperation2()");
    }
}
```

# Applicable Situations：

- 奇幻类角色扮演游戏(RPG),对于游戏角色要施展一个法术时,会有许多特定的检查条件,如魔力是否足够,是否还在冷却时间内,对象是否在法术施展范围内等.如果这些检查条件会按照施展法术的类型而有所不同,那么就可以使用模板方法模式(Template Method)将检查流程固定下来,真正检查的功能则交给各法术子类去实现.另外,一个法术的施展流程和击中计算也可以如同本章范例一样,将流程固定下来,细节交给各法术子类去实现
- 在线游戏的角色登录,也可以使用模板方法模式(Template Method)将登录流程固定下来,例如:显示登录画面,选择登录方法,输入账号密码,向Server请求登录等,然后将登录功能的子类去重新实现其中的步骤.另外,也可以实现不同的登录流程样板来对应不同的登录方式(OpenID,自动创建,快速登录等)



​		