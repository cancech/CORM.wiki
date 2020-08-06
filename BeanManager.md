As mentioned, the BeanManager is responsible for managing the specific beans within the [[Context]]. The [[Configurations|Configuration]] will pull resources from it, push beans into it, and through this allow for instances of classes or types to be easily passed around the application. To push a bean into the BeanManager it must be registered, and registering the bean can be done in one of two ways:

* Instance
* Creator

## Instance

An instance bean is essentially a specific instance of an object or type, that is registered under a name within the BeanManager. The nature of what this truly means is dependent on what type is registered (pointer, reference, or scalar), with the result being the same as if the type was retrieve via a "get" member function. A pointer or reference will pass the pointer or reference around and thus sharing the same instance across multiple actors, whereas a scalar will be passed via copy with all of the ramifications that that bring with it. When an instance is passed, the BeanManager will not be responsible for managing any memory associated with it. Therefore the Configuration will allocated the memory should be then responsible for de-allocating it upon destruction, or some other approach taken based on what is applicable in the specific circumstance. To register an instance simply

```C++
BeanManager::registerBeanInstance<Type>("Name", someInstance);
```

Note that the compiler may be able to deduce the type on its own, however this is not a guarantee. For example when passing a scalar instance the compiler will most likely deduce a scalar type, instead of a reference that may be more desirable. For this reason the Configuration Macros do not take the change and force the type to be specified.

## Creator

This is a more interesting means through which to manage beans. In this situation no instance is created outright, but rather a Creator is specified to indicate how the bean is to be created and managed. There are several Creators provided (see BeanCreator.h):

* corm::SingletonBeanCreator<Type> - creates a singleton instance which is provided as either a pointer or reference (note that scalar is not supported). The creator will ensure that the singleton instance is destroyed when the creator is destroyed (it will only be destroyed when the BeanManager is destroyed when the Context is destroyed)
* corm::FactoryBeanCreator<Type> - creates a new instance each time the bean is resourced, returning either a scalar or a pointer (note that reference is not supported). The creator does not track created instances, and thus will not clean up any memory upon destruction. For this reason it is recommended to use this with scalars to avoid memory leaks.
* corm::SmartSingleBeanCreator<Type, Ptr> - equivalent to the corm::SingleBeanCreator, except that the single pointer is contained within a smart pointer. The type of smart pointer can be specified via the Ptr template and it will default to std::shared_ptr.
* corm::SmartFactoryBeanCreator<Type, Ptr> - equivalent to corm::FactoryBeanCreator, except that the created instance wrapped within a smart pointer. The type of smart pointer can be specified via the Ptr template and it will default to std::shared_ptr.

The type of creator to use is specified when the bean is registered

```C++
BeanManager::registerBean<Type, Creator>();
```

Note that the for the provided creators the bean is not created until the bean is requested for the first time, meaning that if the bean is not resourced the creator will not create it.

It is possible and easy to create custom creators. There are however limitations:

* The creator must have a default constructor. No other constructor is supported or will be used by the BeanManager
* Must contain a create member function corm::ValueWrapper<Type>* create()

The ValueWrapper<Type> is employed to work around limitations of templates within C++, specifically to ensure that type references are not broken while moving through the BeanManager. For example the following is a custom creator which will create int 123 each time it is called.

```C++
struct Example123Creator {
	corm::ValueWrapper<int> create() {
		return 123;
	}
};
```

It could then be used to create a bean as simple as 

```C++
m_beanManager->registerBean<int, Example123Creator>();
```

or within a Configuration file

```C++
BEANS(
	(BEAN, int, Example123Creator, "myNewBean")
)
```


### BEAN Autoregistration

As the description of the Bean Creator indicates, the provided Creators only work with beans that provide a default constructor. This limitation does allow for an extra piece of flexibility, specifically that it does not truly matter if a bean was registered prior to asking for it so long as it can be created by one of these provided Creators. If the bean in question can be created without any extra information, it is possible for it to be registered and created at the time of asking for it. This functionality is disabled by default (since it is only truly applicable for narrow circumstances), however this form of auto-registration can be enabled at compile time via _**ENABLE_BEAN_AUTOREGISTRATION**_. When this flag is defined, when the BeanManager is asked to retrieve a bean which has not been registered yet, it will be registered at that time with a corm::SingletonBeanCreator.

Note that _**ENABLE_BEAN_AUTOREGISTRATION**_ is Header Only, meaning that the library itself need not be recompiled in order to change this behaviour.