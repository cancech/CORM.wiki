The core architecture centres around a map (repository) in _[[BeanManager]]_ where all registered beans are stored. The key to the map is the bean name (under which the bean is registered), however the value is not the bean itself. At least not directly. Instead there are some layers of abstraction in place to ensure a uniform and simple means of accessing the beans. 

## Provider Classes

There are a series of Provider classes (defined in _BeanProvider.h_), which are responsible for the abstraction and mechanism of storing and accessing the beans themselves.

### BaseProvider

The repository (bean map) contains an instance of _BaseProvider_, the top most parent of the Provider classes, which is a pure virtual class (interface). The purpose of _BaseProvider_ is be the anchor of the concrete Provider class that can be stored in the repository. The concrete Provider classes are template classes, and multiple template classes of different types cannot be stored in the same map in C++. Or to put it a different way, the map must define which exact type of the template class it can store within itself. There is no "any" template wildcard that other languages such as Java allow. As the _BaseProvider_'s role is to act purely as a placeholder, there is little to no functionality available to it. In fact the only member function it provides the the _getType()_ which is a pure virtual member function to retrieve the name of the type of the bean stored within as a plain string for error reporting and debugging purposes.

### TypeProvider

As the first subclass of the _BaseProvider_, the _TypeProvider_'s role is to manage and account for the type of the bean. It is a template class whose type corresponds to the type of the bean. The ultimate role of the _TypeProvider_ is to track the type of the bean, but to abstract where the bean comes from or how it is created. In a perfect world the _getBean()_ member function would be pure virtual, however C++ does not allow for virtual template member functions. To get around this limitation _getBean()_ is fully implemented in _TypeProvider_ but it relies on the concrete subclass to provide the bean instance through the pure virtual _provideBean()_ member function that the concrete provider must implement. _provideBean()_ is then called from within _getBean()_ with the expectation that it will populate the _m_beanWrapper_ as a _new_, after which _getBean()_ retrieves the bean itself and cleans up the temporary memory _m_beanWrapper_.

### BeanCreatorProvider

This is a concrete Provider which relies on a template _Creator_ class to determine how the beans are to be created/managed. It does virtually nothing, other than associate _TypeProvider::m_beanWrapper_ with the _Creator_. The _BeanCreatorProvider_ can work with any _Creator_, so long as the _Creator_ matches the appropriate qualifications:

* The _Creator_ has a default constructor.
* The _Creator_ has a public no argument _create()_ member function.
* The _Creator::create()_ member function returns the bean instance as a _ValueWrapper<T>*_ allocated via new.

### BeanInstanceProvider

This is a concrete Provider which provides the specific instance it was created with. It always provides the same instance, meaning:

* Pointers are effectively singleton.
* References are effectively singleton.
* Scalars are, as per the scalar norm, effectively factories.

### ValueWrapper

The ValueWrapper is a supporting class, whose purpose is to act as the middleman between the concrete Provider and the _TypeProvider_, ensuring that the exact same instance that the Provider or _Creator_ wanted to provide is what the _TypeProvider_ received. Issues were encountered with references becoming scalar at some point along the way in the translation (i.e.: rather than being a reference to the original instance it became its own instance). The ValueWrapper ensures that this does not happen. It is an extremely simple struct, designed to server this exact purpose only.

## BeanManager

The _[[BeanManager]]_ is at the core of CORM functionality, as it tracks all of the beans and allows for them to be added and retrieved. It is here that the Providers explained above are put into use. 

### Bean Registration

When a bean is registered, depending on how it was registered a concrete provider will be created for it.

* _registerBean()_ will create a _BeanCreatorProvider_ using whichever _Creator_ the client code specifies (defaulting to SingletonBeanCreator if no default was specified)
* _registerBeanInstance()_ will create a _BeanInstanceProvider_ using whichever instance was specified.

If the bean can be added (a series of checks are performed to ensure no duplicate beans and the like), the created concrete Provider is then added to the repository under the specified bean name.

### Bean Retrieval

The retrieval of beans is slightly more complex, however ultimately still straight forward. Regardless of how the bean was registered, or what concrete Provider is has, the same mechanism for retrieval is employed. Before anything else can be done, a quick check is performed to ensure that the bean request is in fact already registered. If it isn't, if [[Bean Autoregistration|BeanManager]] is enabled it is registered using the default _Creator_, or an exception is thrown.

The act of retrieving the bean itself is about what one can expect, get the appropriate Provider from the repository, get the bean from it, and return it. The only extra comes in the form of _m_beanNameStack_ which is in place to allow for cycle dependency checking. It is possible that attempting to create one bean will cause it to attempt to retrieve another bean, and so on, meaning that it is entirely possible for a cycle to exist where a bean will inadvertently be dependent on itself (i.e.: beanA requires beanB, which requires beanC, which required beanA). The cycle check will determine when this happens, throwing an exception indicating where the cycle exists.

## Configuration

Where _[[BeanManager]]_ is the core, the _[[Configuration]]_ is the cornerstone. The expectation is that the client code will never touch upon the _[[BeanManager]]_ directly, but rather perform all bean processing by means of _[[Configuration]]_ classes. These classes allow the client to retrieve beans as resources and provide new beans in turn, or it can make use of only one (just pull in resources or just providing bean), or neither. The _[[Configuration]]_ manages any/all resources it requires as private members, meaning that the _[[Configuration]]_ cannot be instantiated until all required resources are available. To facilitate with this process a _ConfigurationWrapper_ is created for each _[[Configuration]]_ when it is registered.

### ConfigurationWrapper

As the name implies, the _ConfigurationWrapper_ is a wrapper class for the _[[Configuration]]_. Since the _[[Configuration]]_ itself cannot be initialised until after all required resources are available in the _[[BeanManager]]_, the _ConfigurationWrapper_ is used to track what resources the _[[Configuration]]_ is waiting on. The _[[Configuration]]_ provides a list of resources it requires via the static _getResourceNames()_ member function, the _ConfigurationWrapper_ stores all of these names as _m_waitingResources_ and during each _areResourcesSatisfied()_ check determines which of the waiting resources have become available. Once _m_waitingResources_ has been depleted, the _[[Configuration]]_ has all of its resources fulfilled, and it can be initialised. This is the main duty of the _ConfigurationWrapper_, however it acts as an intermediary for the uninitialised _[[Configuration]]_ in order debug related means. Ultimately until the _[[Configuration]]_ itself has been initialised, the _ConfigurationWrapper_ is the only way through which to retrieve any information about the _[[Configuration]]_. In this manner it can be considered to act as the metadata for the uninitialised _[[Configuration]]_.

### ConfigurationWrapperInterface

The _ConfigurationWrapper_ is a template class, with the template being the _[[Configuration]]_ class that it is wrapping. As per what was described in the Provider section above, there is no "any" template wildcard, meaning that for the _[[Context]]_ to track the _ConfigurationWrapper_ it must know what exact type the template is. This makes dealing with _ConfigurationWrappers_ in a uniform or simple manner impossible, which is where the _ConfigurationWrapperInterface_ comes in. It is a pure virtual class, that provides as pure virtual member functions all of the necessary features that the _[[Context]]_ requires to interact fully with the _ConfigurationWrapper_, without needing to rely on the _[[Configuration]]_ class type. Thus _ConfigurationWrapperInterface_ is what the _[[Context]]_ will primarily see.

## Context

Where _[[BeanManager]]_ is the core, and _[[Configuration]]_ is the cornerstone, the _[[Context]]_ is the glue that holds everything together. It is the _[[Context]]_ that manages _[[Configurations|Configuration]]_, and that provides the _[[BeanManager]]_ that the _[[Configurations|Configuration]]_ use. In that respect it has a singular purpose: take in any number of _[[Configurations|Configuration]]_ and process them. Registering a _[[Configuration]]_ will create the _ConfigurationWrapper_ for it (and all of its dependent _[[Configurations|Configuration]]_) and when all have been registered via _assemble()_ it will attempt to initialise all registered _[[Configurations|Configuration]]_.

### Assemble Configuration

The process of assembling the _[[Context]]_ is ultimately rather straight forward. It continuously iterates across all of the _[[Configurations|Configuration]]_ until a point is reached where no _[[Configuration]]_ is loaded. This can occur in one of two situations:

* All _[[Configurations|Configuration]]_ has been loaded - SUCCESS!!
* All remaining _[[Configurations|Configuration]]_ have unfulfilled resources - FAILURE!!

If successful, this means that the _[[Context]]_ is sane, and the application can proceed forward with its purpose. If there are unfulfilled resources, that means that not all _[[Configurations|Configuration]]_ have been able to retrieve their necessary resources, which means either a resource is missing from the _[[Context]]_, or a dependency cycle exists between one or more _[[Configurations|Configuration]]_. The _verifyContext()_ will determine which is it, making use of the _CircularDependencyChecker_ to find any cycles.

### CircularDependencyChecker

The _CircularDependencyChecker_ is populated with the details of all of the _[[Configurations|Configuration]]_ that are as of yet waiting to be resolved. Namely:

* The name of the configuration (for reporting and tracking purposes)
* The list of resources it is still waiting on
* The list of beans that it provides

all of which is retrieved from the _ConfigurationWrapperInterface_ of the pending _[[Configurations|Configuration]]_. To determine whether a cycle is in place, the _CircularDependencyChecker_ iterates across each _[[Configuration]]_ and follows each of its resources. If it determines that it has previously visited the _[[Configuration]]_, a cycle exists and the details of the cycle are reported.