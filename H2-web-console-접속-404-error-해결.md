### application.yml (or application.properties) 파일에서 

````{.yml}
spring : 
  h2 :
    console :
      enabled : true
````

console enabled true로 설정!

### 

````{.java}

@Bean
	public ServletRegistrationBean h2servletRegistration() {
		ServletRegistrationBean registration = new ServletRegistrationBean(new WebServlet());
		registration.addUrlMappings("/console/*");
		return registration;
	}

````
이 코드가 있는지 살펴보고, urlmapping이 되어있는 대로 
localhost:8080/console
로 접속해야함. 

나는 h2-console 로 수십번 접속해서 404error를 맞았다...