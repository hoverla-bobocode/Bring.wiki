General agreed API

`public interface ApplicationContext {`
    `Object getBean(String name);`

    `<T> T getBean(Class<T> beanType);`

    `<T> T getBean(String name, Class<T> beanType);`

    `<T> Map<String, T> getAllBeansByType(Class<T> beanType);`

    `Map<String, Object> getAllBeans();`
    
    `<T> void registerBean(String name, T instance, Class<T> beanType);`
    
    `<T> String registerBean(T instance, Class<T> beanType);`
`}`