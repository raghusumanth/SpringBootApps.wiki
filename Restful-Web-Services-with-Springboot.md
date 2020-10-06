* HTTP Request Methods: GET, POST, DELETE
* Exception Handling: Validation, HATEOS
* HTTP Response Status: 200,400,404,5xx
* Versioning
* Swagger
* Filtering
* Monitoring
* Content Negotiation
* Internationalization

To convert Bean as JSON response we should have Getter methods implemented in the beans otherwise automatic conversion to JSON will not happen.

what is dispatcher servlet?
Springboot starter web has a dependency on SpringWebMVC framework. So we get dispatcher servlet class in our classpath. 

* DispatcherServletAutoConfiguaration
* ErrorMvcAutoConfiguration
* DefaultErrorViewResolverConfiguration
* WhitelabelErrorViewConfiguration
* HttpMessageConvertersAutoConfiguration 
* JacksonAutoConfiguration: Jackson2ObjectMapper does the convertion from Json to beans and beans to JSON.


Above configurations are getting fired because of SpringbootAutoConfiguration. Springboot looks at all the jars available on the classpath and tries to autoconfigure them.

dispatcherServlet is handling all the requests. it is mapped to [/] root of the web application. All requests goes to dispatcher servlet. This follows a pattern called FrontController. Dispatcher Servlet is the front controller for SpringWebMVC framework. Dispatcher servlet knows different mappings available in the application. Once dispatcher servlet receives the request it determines which is the right controller to execute the request. it looks for the URI and request method. @ResponseBody will map the response of a controller by a Message Convertor to a different format. Here the message convertor used is jackson. 

Default NoArgConstructor is required in the bean to convert input json to a bean object. 

ResponseEntity is part of Springframework. it is basically extension of HttpEntity. We can additionally send status code back with ResponseEntity. ServletUriComonentsBuilder is used to return the url to client.
`URI location=ServletUriComponentBuilder().path("/{id}").buildAndExpand(savedUser.getId()).toUri();  return ResponseEntity.created(location).build(); `
With this location will be sent in headers.

### ExceptionHandling:
@ResponseStatus(HttpStatus.NOT_FOUND) on custom exception class will change the output response status once the custom exception is thrown. 
@ControllerAdvice is the component for classes that declare methods that needs to be shared across multiple controller classes. We typically use it for handling exceptions. 

Validation:
<dependency>    
    <groupId>org.springframework.boot</groupId>    
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>

### HATEOAS:
sending other related resources which might be useful along with requested resource is called is HATEOS(HypermediaAsTheEngineOfApplicationState)
I18n:
ContentNegotiation:
Swagger:


### Annotations:

@PathVariable @RequestBody @ResponseBody @RestController @Controller @GetMapping @PutMapping @PostMapping @DeleteMapping @RequestMapping @Component @Service @Repository @ControllerAdvice @ExceptionHandler @ResponseStatus @Data @Getters @Setters @Builder @AllArgsContructor @NoArgsConstructor @ToString @HashCodeAndEquals @Id @NotNull @Unique @Past @Valid @Size 