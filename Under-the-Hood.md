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