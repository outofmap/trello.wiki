#### Login [post method]에서 spring security를 적용하는 설정을 마쳤다고 생각했는데 302error가 발생했다.
참조 url: http://www.namooz.com/2015/12/07/spring-boot-thymeleaf-10-spring-boot-security-final/  

#### UserController에서 Login (post method) method를 없애야함. 
login시 username(또는 개발자의 custom유저 정보)와 password의 대조 및 확인 후 권한 부여하는 모든 작업. 
즉 원래 UserController의 login메소드에 내가 구현했던 로직을 모두 
````
CustomUserDetailsService implements UserDetailsService 
````
UserDetailsService를 상속하는 Service클래스에서 처리해주니까 login post method는 controller에 없어야 함.    

#### Login시 받는 유저의 정보가 무엇인가? 
login정책에 따라 유저에게 입력받는 정보가 다르다.Ex) id/password 인지 userName/password인지 email/password   
userName이 default이기 때문에, email를 받고 있다면 해야할 일이 있다. 
````
<input id="email" type="email" class="validate" name="email">
//configure  method에서 
                                .and().formLogin()
				.loginPage("/loginpage")
				.loginProcessingUrl("/login")
				.usernameParameter("email")     //usernameParameter 지정
				.passwordParameter("password")
				.defaultSuccessUrl("/boards",true)
				.permitAll()
````
name field에 설정한 이름대로 (ex.email) usernameParameter를 지정해줘야한다. 

* defaultSuccessUrl 은 로그인 성공시 이동할 페이지의 url이다. 