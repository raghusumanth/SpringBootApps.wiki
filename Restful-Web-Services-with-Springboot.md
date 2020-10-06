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
LocaleResolver
 - Default Locale - Locale.US
 - ResourceBundleMessageSource: for handling properties

Content Negotiation: json/xml requset/response formats. Explore other response formats available. Browsers give preference to XML over JSON (They send Accept header with application/xml). 
Swagger: Swagger2 and Swagger3. /swagger-ui.html, /v2/api-docs, 
Standard used for documentation in SOAP is WSDL. there is no standard for restfulservices. We use Swagger as popular documentataion format for restful services. @Configuration, @EnableSwagger. Docket is defined in Swagger which returns a Docket.

We can modify the default data in swagger as below.
@Bean
public Docket api(){
return new Docket(DocumentType.SWAGGER_2)
	.apiInfo(DEFAULT_API_INFO_OBJECT)
	.produces(DEFAULT_PRODUCES_AND_CONSUMES_SET)
	.consumes(DEFAULT_PRODUCES_AND_CONSUMES_SET);
}


@ApiModel(description="All details of the ApiDocumentation")
@ApiModelProperty(notes="Birth date should be in the past")
All Swagger Annotations are defined in  swagger-annotations jar


Monitoring Springboot APIs: actuator, hal-browser.
HAL: HypertextApplication Language: Makes it easy to consume actuator urls.
management.endpoints.web.exposure.include=*

for hal browser: http://localhost:8080/

static filtering: we use @JsonIgnore at feild level.

Dynamic Filtering:
Using MappingJacksonValue we can perform dynamic filtering.


SomeBean somebean=new SomeBean("value1","value2","value3");
SimpleBeanPropertyFilter filter=SimpleBeanPropertyFilter.filterOutAllExcept("field1","field2");
FilterProvider filters=new SimpleFilterProvider().addFilter("somebeanfilter",filter);
MappingJacksonValue mapping=new MappingJacksonValue(someBean);
mapping.setFilters(filters);
return mapping;

@JsonFilter("somebeanfilter")
public class SomeBean{
private String field1;
private String field2;
private String field3;
//constructors
//setters and getters
}


versioning:
MediaType Versioning
URI Versioning
Parameter Versioning
Cons of different versioning: URI Pollution, Misuse of HTTP Headers, Caching etc.
Versioning by Headers and Content Negotiation Approach
Mimetype Versioning

No perfect solution for versioning.
Before start building api..finalize on versioning.



Basic Authentication in Spring Security:
Different ways of authentication:
basic authentication where we send userid and password as part of the request.
other forms of authentication are Digest where password digest is created and sent across the apis. other options are OAuth/OAuth2 and JWT tokenization.








### Annotations:

@PathVariable @RequestBody @ResponseBody @RestController @Controller @GetMapping @PutMapping @PostMapping @DeleteMapping @RequestMapping @Component @Service @Repository @ControllerAdvice @ExceptionHandler @ResponseStatus @Data @Getters @Setters @Builder @AllArgsContructor @NoArgsConstructor @ToString @HashCodeAndEquals @Id @NotNull @Unique @Past @Valid @Size 