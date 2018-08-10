# Definition

Define a family of algorithms,encapsulate each one,and make them interchangeable.Strategy lets the algorithm vary independently from clients that use it.

定义一组算法，将每个算法都封装起来，并且使它们之间可以互换。该模式让算法独立于使用它的客户端 

![img](https://images2015.cnblogs.com/blog/974944/201703/974944-20170312001721904-357985762.png) 

# Participants

The classes and objects participating in this pattern are:

## Strategy (SortStrategy)

- declares an interface common to all supported algorithms. Context uses this interface to call the algorithm defined by a ConcreteStrategy

## ConcreteStrategy (QuickSort, ShellSort, MergeSort)

- implements the algorithm using the Strategy interface

## Context (SortedList)

- is configured with a ConcreteStrategy object
- maintains a reference to a Strategy object
- may define an interface that lets Strategy access its data.

# Structure

```csharp
using UnityEngine;

namespace StrategyStructure
{
    public class StrategyStructure : MonoBehaviour
    {
        // Use this for initialization
        void Start()
        {
            Context context;

            context = new Context(new ConcreteStrategyA());
            context.ContextInterface();

            context = new Context(new ConcreteStrategyB());
            context.ContextInterface();

            context = new Context(new ConcreteStrategyC());
            context.ContextInterface();
        }
    }

    /// <summary>
    /// declares an interface common to all support algorithms.Context uses this interface to 
    /// call the algorithm defined by a ConcreteStrategy
    /// </summary>
    abstract class Strategy
    {
        public abstract void AlgorithmInterface();
    }

    /// <summary>
    /// implements the algorithm using the Strategy interface
    /// </summary>
    class ConcreteStrategyA : Strategy
    {
        public override void AlgorithmInterface()
        {
            Debug.Log("Call ConcreteStrategyA.AlgorithmInterface()");
        }
    }

    class ConcreteStrategyB : Strategy
    {
        public override void AlgorithmInterface()
        {
            Debug.Log("Call ConcreteStrategyB.AlgorithmInterface()");
        }
    }

    class ConcreteStrategyC : Strategy
    {
        public override void AlgorithmInterface()
        {
            Debug.Log("Call ConcreteStrategyC.AlgorithmInterface()");
        }
    }

    /// <summary>
    /// is configured with a ConcreteStrategy object
    /// maintains a reference to a Strategy object
    /// may define an interface that lets Strategy access its data
    /// </summary>
    class Context
    {
        private Strategy _strategy;

        public Context(Strategy strategy)
        {
            this._strategy = strategy;
        }

        public void ContextInterface()
        {
            _strategy.AlgorithmInterface();
        }
    }
}
```

# Summarize

## Benefit

## Defect

## Applicable Situations

- 有些角色扮演型游戏(RPG)的属性系统,会使用"转换计算"的方式来获取角色最终要使用的属性.例如:玩家看到角色界面上只会显示"体力","力量","敏捷"......,但实际在运用攻击计算时,这些属性会被再转换为"生命力","攻击力","闪避率".......而之所以会这样设计的原因在于,该游戏有"职业"的设置,对于不同的"职业",在计算转换时会有不同的转换方式,利用策略模式(Strategy)将这些转换公式独立出来是比较好的.
- 游戏角色操作载具时,会引用角色当前对该类型载具的累积时间,并将之转换为"操控性",操控性越好,就越能控制该载具.而获取操控性的计算公式,也可以利用策略模式(Strategy)将其独立出来
- 网络在线游戏往往需要玩家注册账号,注册账号有多种方式,例如OpenID(Facebook,Google+),自建账号,随机产生等.通过策略模式(Strategy)可以将不同账号的注册方式独立为不同的登录策略.这样做,除了可以强化项目的维护,也可以方便转换到不同的游戏项目上,增加重复利用的价值.

## Compare

* Flyweight 模式

有时候使用Flyweight模式让多个地方可以共用某` ConcreteStrategy`角色。

* Abstract Factory 模式

使用Strategy 模式可以整体地替换算法，使用Abstract Factory 模式则可以整体地替换具体工厂、零件和产品。

* Strategy 模式

使用Strategy模式和Stat额模式都可以替换被委托对象，而且它们的类之间的关系也很相似。但是两种模式的目的不同。

在Strategy模式中，`ConcreteStrategy` 角色是表示算法的类。在Strategy模式中，可以替换被委托对象的类。如果没有必要，也可以不替换。

而在State模式中，` ConcreteState` 角色是表示状态的类。在State 模式中，每次状态变化时，被委托对象的类都必定被替换。

