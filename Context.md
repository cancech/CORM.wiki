The Context can be viewed as a sandbox within which beans can be shared by means of a [[BeanManager]] dedicated to the Context. There is no manner through which to share beans between Context's directly, therefore custom bridging code will have to be provided in order to facilitate that form of sharing.

## Creating a Context

Creating a new Context is as simple as creating an instance of the Context class. The Context will create the [[BeanManager]] instance for itself, and allow the registration of [[Configuration]] classes. Once all of the desired [[Configurations|Configuration]] are registered, the Context must be assembled at which time it will attempt to create and initialise all registered configurations. If there is an issue encountered during the assembly (primarily missing resource, type mismatch, or circular dependency between [[Configurations|Configuration]]) an exception will be thrown indicating where and why assembling the Context failed.

```C++
corm::Context sampleContext;
sampleContext.registerConfiguration<Config1, Config2, Config3>();
sampleContext.registerConfiguration<Config4>();
sampleContext.assemble();
```
Note that the [[Configuration]] class instances are not passed into the Context (their creation would most likely fail due to missing resources at this stage), but rather their type is passed through the template. Any number of [[Configuration]] class types can be passed in to a single call to registerConfiguration (minimum one).

## Destroying a Context

The life-cycle of the context is tied to the life-cycle of the Context class. Once that instance is destroyed, all of the registered [[Configurations|Configuration]] will be destroyed, and any beans which are managed by the [[BeanManager]] will be destroyed as well.

## Managing Beans Across Contexts

There may be times when it becomes necessary to combine beans that are either shared across different Contexts, or beans that live outside of any given single Context. To account for these situations the Context class has the ability to register beans directly (inject a bean from outside the context), or to extract beans from within a Context to be used outside of it. To facilitate both of these situations, the Context actually extends the [[BeanManager]] allowing for direct access to beans already registered within the Context (via [[BeanManager]]::getBean<Type>()), or to manually register one off beans using either [[Creators|BeanManager]] or an existing instance. Note that the bean life-cycle rules do not change for beans that are registered or retrieved in this manner. Meaning:

* Any bean retrieved from a Context will be subject to the life-cycle of the Context from which it came (as per the subsequent points)
* Destruction of a Context will in turn destroy all registered Creators, with each Creator determining how to manage any memory it allocates (i.e.: SingletonBeanCreator will destroy the instance, whereas FactoryBeanCreator leaves the memory management to the client)
* Any instances registered with the Context are not handled at all, and it is expected that whomever created the instance will then bear the responsibility for managing its life-cycle.