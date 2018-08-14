# Definition

Provide a surrogate or placeholder for another object to control access to it.

为其他对象提供一种代理以控制对这个对象的访问。 

![img](https://images2015.cnblogs.com/blog/974944/201703/974944-20170312004708029-1436525428.png) 

# Participants

The classes and objects participating in this pattern are:

## Proxy 

* maintains a reference that lets the proxy access the real subject. Proxy may refer to a Subject if the RealSubject and Subject interfaces are the same.
* provides an interface identical to Subject's so that a proxy can be substituted for for the real subject.
* controls access to the real subject and may be responsible for creating and deleting it.
* other responsibilites depend on the kind of proxy:

remote proxies are responsible for encoding a request and its arguments and for sending the encoded request to the real subject in a different address space.

virtual proxies may cache additional information about the real subject so that they can postpone accessing it. For example, the ImageProxy from the Motivation caches the real images's extent.
protection proxies check that the caller has the access permissions required to perform a request.

## Subject

* defines the common interface for RealSubject and Proxy so that a Proxy can be used anywhere a RealSubject is expected.

## RealSubject

* defines the real object that the proxy represents.

# Structure

```csharp
using UnityEngine;

namespace ProxyStructure
{
	public class ProxyStructure : MonoBehaviour {
	
		void Start () {
            // Create proxy and request a service
            Proxy proxy = new Proxy();
            proxy.Request();
		}
	}

    public abstract class Subject
    {
        public abstract void Request();
    }

    public class RealSubject : Subject
    {
        public override void Request()
        {
            Debug.Log("Called RealSubject.Request()");
        }
    }

    public class Proxy : Subject
    {
        private RealSubject _realSubject;

        public override void Request()
        {
            // Use 'lazy initialization'
            if (_realSubject == null)
            {
                _realSubject = new RealSubject();
            }

            _realSubject.Request();
        }
    }
}
```

# Summarize

## Benefit

## Defect

## Applicable Situations

## Compare