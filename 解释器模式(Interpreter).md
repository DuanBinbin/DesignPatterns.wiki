# Definition

Given a language,define a representation for its grammer along with an interpreter that uses the representation to interpret sentences in the language.

给定一门语言，定义它的文法的一种表示，并定义一个解释器，该解释器使用表示来解释语言中的句子。

**GoF定义**

定义一个程序设计语言所需要的语句，并提供解释来解析（执行）该语言。

![img](https://images2015.cnblogs.com/blog/974944/201703/974944-20170312004953123-1394501110.png) 

# Participants

The classes and objects participating in this pattern are:

## AbstractExpression

- declares an interface for executing an operation

## TerminalExpression

- implements an Interpret operation associated with terminal symbols in the grammar.
- an instance is required for every terminal symbol in the sentence.

## NonterminalExpression 

- one such class is required for every rule R ::= R1R2...Rn in the grammar
- maintains instance variables of type AbstractExpression for each of the symbols R1 through Rn.
- implements an Interpret operation for nonterminal symbols in the grammar. Interpret typically calls itself recursively on the variables representing R1 through Rn.

## Context 

- contains information that is global to the interpreter

## Client

- builds (or is given) an abstract syntax tree representing a particular sentence in the language that the grammar defines. The abstract syntax tree is assembled from instances of the NonterminalExpression and TerminalExpression classes
- invokes the Interpret operation

# Structure

```csharp
using System.Collections;
using UnityEngine;

namespace InterpreterStructure
{
	public class InterpreterStructure : MonoBehaviour {
	
		void Start () {
            Context context = new Context();

            // Usually a tree
            ArrayList list = new ArrayList();

            // Populate's abstract syntax tree's
            list.Add(new TerminalExpression());
            list.Add(new NonterminalExpression());
            list.Add(new TerminalExpression());
            list.Add(new TerminalExpression());

            // Interpret
            foreach (AbstractExpression exp in list)
            {
                exp.Interpret(context);
            }
		}
	}

    public class Context { }


    public abstract class AbstractExpression
    {
        public abstract void Interpret(Context context);
    }

    public class TerminalExpression : AbstractExpression
    {
        public override void Interpret(Context context)
        {
            Debug.Log(GetType() + "Called Terminal.Interpret");
        }
    }

    public class NonterminalExpression : AbstractExpression
    {
        public override void Interpret(Context context)
        {
            Debug.Log(GetType() + "Called Nonterminal.Interpret()");
        }
    }
}
```

# Summarize

## Benefit

## Defect

## Applicable Situations

## Compare