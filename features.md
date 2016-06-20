WEB: 
WebContentGenerator
ResourceHttpRequestHandler
RequestBodyAdvice
java.util.concurrent.CompletableFuture as an @Controller method return value type. 

JMS : 

The autoStartup attribute can be controlled via JmsListenerContainerFactory.
The type of the reply Destination can now be configured per listener container.
The value of the @SendTo annotation can now use a SpEL expression.
The response destination can be computed at runtime using JmsResponse
@JmsListener is now a repeatable annotation to declare several JMS containers on the same method (use the newly introduced @JmsListeners if you’re not using Java8 yet). 

TEST:
 ReflectionTestUtils now supports setting and getting static fields, including constants.
The original ordering of bean definition profiles declared via @ActiveProfiles is now retained in order to support use cases such as Spring Boot’s ConfigFileApplicationListener which loads configuration files based on the names of active profiles.
@DirtiesContext supports new BEFORE_METHOD, BEFORE_CLASS, and BEFORE_EACH_TEST_METHOD modes for closing the ApplicationContext before a test — for example, if some rogue (i.e., yet to be determined) test within a large test suite has corrupted the original configuration for the 

4.3.0 NEW


     Built-in support for HTTP HEAD and HTTP OPTIONS.

    New @GetMapping, @PostMapping, @PutMapping, @DeleteMapping, and @PatchMapping composed annotations for @RequestMapping.
        See Composed @RequestMapping Variants for details. 

    New @RequestScope, @SessionScope, and @ApplicationScope composed annotations for web scopes.
        See Request scope, Session scope, and Application scope for details. 
    New @RestControllerAdvice annotation with combined @ControllerAdvice with @ResponseBody semantics.
    @ResponseStatus is now supported at the class level and inherited by all methods.
    New @SessionAttribute annotation for access to session attributes (see example).
    New @RequestAttribute annotation for access to request attributes (see example).
    @ModelAttribute allows preventing data binding via binding=false attribute (see reference).
    Consistent exposure of Errors and custom Throwables to MVC exception handlers.
    Consistent charset handling in HTTP message converters, including a UTF-8 default for multipart text content.
    Static resource handling uses the configured ContentNegotiationManager for media type determination.
    RestTemplate and AsyncRestTemplate support strict URI variable encoding via DefaultUriTemplateHandler.
    AsyncRestTemplate supports request interception. 


     Hibernate ORM 5.2 (still supporting 4.2/4.3 and 5.0/5.1 as well, with 3.6 deprecated now)
    Jackson 2.8 (minimum raised to Jackson 2.6+ as of Spring 4.3)
    OkHttp 3.x (still supporting OkHttp 2.x side by side)
    Netty 4.1
    Undertow 1.4
    Tomcat 8.5.2 as well as 9.0 M6 