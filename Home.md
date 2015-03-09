# DI Comparison

**plain** package contains sample application classes with typical dependencies. This package is used for Picocontainer demo, Spring "direct" demo.

**annotated** package contains the same application but annotated with @Inject and @Component. This package is used for Guice demo, Spring autoscan demo.

special support classes (unnecessary, but demonstrating an important DI feature):

* annotated/AnnotatedServerRegistrar.java // required by Spring autoscan demo
* GuiceServerRegistrar.java // required by Guice demo
* ServerRegistrar.java // required by Pico demo and Spring "direct" demo

## Actual DI demos:

* AppPlain.java  // plain java app without DI
* AppGuice.java  // obviously Guice impl
* AppPico.java   // Picocontainer impl
* AppSpring.java // Spring in "direct" mode
* AppSpringAutoScan.java // Spring in package autoscan mode and @Configuration registry 

## Comments
* Spring autoscan with java configuration: one of the standard ways to use Spring, but xml configuration is the most popular, I don't show it in this comparison, because xml isn't cool in 2015 :)
* Spring "direct": actually I've never seen any app using Spring in this way, I just wanted to make Spring behave as close to Picocontainer as possible and mostly succeeded. 

## Warning
Many things are different in those containers under the hood, the goal of the demo was to show the difference in terms of end user syntax and implementation of few useful features. However real life benefits and flaws can also lay in containers' internal implementation.