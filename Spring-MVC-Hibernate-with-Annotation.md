###Important Annotation
* @EnableWebMVC
* @ComponentScan

###Steps to make Spring MVC with annotation 
*  AbstractAnnotationConfigDispatcherServletInitializer - Dispatcher Servlet
*  Extends class AbstractAnnotationConfigDispatcherServletInitializer and implement functions 
   - getRootConfigClasses() : Bean creation class configured here, AppConfig
   - getServletConfigClasses() : Servlet configuration class
   - getServletMappings() : Map dispatcher servlet to URL

* WebMvcConfigurerAdapter - Configure spring mvc project
* AppConfig class extends WebMvcConfigurerAdapter & implements Spring MVC functions
   - Add InternalViewResolver, adding suffix & prefix.
   - Configuration for static resources
   
###Annotation based Hibernate configuration
* 


