# Definition

Separate the construction of  a complex object from its representations so that the same construction process can create different representations.

将一个复杂对象的构造与它的表示分离，使同样的构建过程可以创建不同的表示。

![img](https://images2015.cnblogs.com/blog/974944/201703/974944-20170312003212201-2083011111.png) 



# Participants

The classes and objects participating in this pattern are:

## Builder 

- specifies an abstract interface for creating parts of a Product object

## ConcreteBuilder 

- constructs and assembles parts of the product by implementing the Builder interface
- defines and keeps track of the representation it creates
- provides an interface for retrieving the product

## Director

- constructs an object using the Builder interface

## Product

- represents the complex object under construction. ConcreteBuilder builds the product's internal representation and defines the process by which it's assembled
- includes classes that define the constituent parts, including interfaces for assembling the parts into the final result

# Structure

```csharp
public class BuilderStructure : MonoBehaviour
    {
        // Use this for initialization
        void Start()
        {
            // create director and builders
            Director director = new Director();
            Builder builder1 = new ConcreteBuildA();
            Builder builder2 = new ConcreteBuildB();

            director.Construct(builder1);
            director.GetResult().ShowProduct();

            director.Construct(builder2);
            director.GetResult().ShowProduct();
        }
    }

    /// <summary>
    /// 建造指示者
    /// </summary>
    public class Director
    {
        private Product m_Product;

        public Director()
        {

        }

        /// <summary>
        /// 构建
        /// </summary>
        /// <param name="theBuilder">功能实现者接口</param>
        public void Construct(Builder theBuilder)
        {
            m_Product = new Product();
            theBuilder.BuildPart1(m_Product);
            theBuilder.BuildPart2(m_Product);
        }

        /// <summary>
        /// 获取成品
        /// </summary>
        /// <returns>产品</returns>
        public Product GetResult()
        {
            return m_Product;
        }
    }

    /// <summary>
    /// 功能实现者接口
    /// </summary>
    public abstract class Builder
    {
        public abstract void BuildPart1(Product product);
        public abstract void BuildPart2(Product product);
    }

    /// <summary>
    /// 具体功能实现A
    /// </summary>
    public class ConcreteBuildA : Builder
    {
        public override void BuildPart1(Product product)
        {
            product.AddPart("ConcreteBuildA_BuildPart1");
        }

        public override void BuildPart2(Product product)
        {
            product.AddPart("ConcreteBuildA_BuildPart2");
        }
    }

    /// <summary>
    /// 具体功能实现者B
    /// </summary>
    public class ConcreteBuildB : Builder
    {
        public override void BuildPart1(Product product)
        {
            product.AddPart("ConcreteBuildB_BuildPart1");
        }

        public override void BuildPart2(Product product)
        {
            product.AddPart("ConcreteBuildB_BuildPart2");
        }
    }

    /// <summary>
    /// 产品
    /// </summary>
    public class Product
    {
        private List<string> m_Part = new List<string>();

        public Product()
        {

        }

        public void AddPart(string part)
        {
            m_Part.Add(part);
        }

        public void ShowProduct()
        {
            foreach (string part in m_Part)
            {
                Debug.Log(GetType() + "ShowProduct : " + part);
            }
        }
    }
```



# Applicable Situations

- 在奇幻类型的角色扮演游戏中,设计者为了增加法术系统的声光效果,在施展法术时,大多会分成不同的段落来呈现法术特效.例如发射前的法术吟唱特效,发射时的特效,法术在进行时的特效,击中对手时的特效,对手被打中时的特效,最后消失时的特效.有时为了执行性能的考虑,会在施展法术时,就将所有特效全部准备完成.这个时候就可以利用建造者模式(Builder)将所有特效组装完成
- 游戏的用户界面(UI)就如同一般的网页或App,有时也会有复杂的版面配置和信息显示.利用建造者模式(Builder)可以将界面的呈现,分成不同的区域或内容来实现,让界面也可以有"功能装组"的应用方式