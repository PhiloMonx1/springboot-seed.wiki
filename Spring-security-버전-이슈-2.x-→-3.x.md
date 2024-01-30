Spring security 버전 이슈 2.x → 3.x ([출처1](https://krksap.tistory.com/2191), [출처2](https://nahwasa.com/entry/%EC%8A%A4%ED%94%84%EB%A7%81%EB%B6%80%ED%8A%B8-30%EC%9D%B4%EC%83%81-Spring-Security-%EA%B8%B0%EB%B3%B8-%EC%84%B8%ED%8C%85-%EC%8A%A4%ED%94%84%EB%A7%81-%EC%8B%9C%ED%81%90%EB%A6%AC%ED%8B%B0) , [출처3](https://www.inflearn.com/questions/787320/spring-boot-%EC%B5%9C%EC%8B%A0-3-xx-%EB%B2%84%EC%A0%84-security-%EC%84%A4%EC%A0%95-%EA%B3%B5%EC%9C%A0%EB%93%9C%EB%A6%BD%EB%8B%88%EB%8B%A4) , [출처4](https://velog.io/@persestitan/Spring-Security-3.0.0%EB%B2%84%EC%A0%84%EC%97%90%EC%84%9C%EC%8A%A4%ED%94%84%EB%A7%81-%EC%8B%9C%ED%81%90%EB%A6%AC%ED%8B%B0-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0))

- 23.07.29 발생, 23.07.29 해결
- - -
##### 😓 분석
변경 사항에 대한 언급은 다양하게 있으나 Spring security가 3.0에 들어와서 계속해서 변경을 진행하고 있는지, 
<br>토픽에서 제공하는 몇 가지 구현방식은 3.12에서 변경된 경우가 많았다. (Bean 등록이 자꾸 안된다ㅠ)
<br><b>4가지 출처 모두 결론적으로 해결책을 제시하지 못함. (도움은 되었다ㅎㅎ)</b>
- - -

```java
package springboot.seed.configuration;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
public class SecurityConfig {

	@Bean
	public SecurityFilterChain securityFilterChain(HttpSecurity httpSecurity) throws Exception {
		return httpSecurity
				.httpBasic().disable()
				.csrf().disable()
				.cors().and()
				.authorizeRequests()
				.antMatchers("/api/**").promitAll()
				.antMatchers("/api/v1/members/join", "/api/v1/members/login").promitAll()
				.and()
				.sessionManagement()
				.sessionCreationPolicy(SessionCreationPolicy.STATELESS)
//				.addFilterBefore(new JwtTokenFilter(memberService, secretKey), UsernamePasswordAuthenticationFilter.class)
				.and()
				.build();
	}
}
```
> 2.7.5 기준 제시 코드이다. 해당 코드의 역할을 중심으로 직접 SecurityFilterChain을 구현해야 한다.
<br>
<details>
<summary>보안 관련 초기 세팅</summary>

```java
.httpBasic().disable()
.csrf().disable()
.cors().and()
```
해당 코드줄의 역할은 순서대로 HTTP 기본 보안 해제 , csrf 해제, cors 적용이다. 

실제 개발단계에선 csrf를 비활성화 하는 것은 미친짓인 것 같다.
</details>
<details>
<summary>핵심 인증 인가</summary>

```java
.authorizeRequests()
.antMatchers("/api/**").promitAll()
.antMatchers("/api/v1/members/join", "/api/v1/members/login").promitAll()
```
엔드포인트 기준으로 인증 인가에 대한 설정을 하는 부분이다.
</details>
<details>
<summary>보안 관련 초기 세팅</summary>

```java
.sessionManagement()
.sessionCreationPolicy(SessionCreationPolicy.STATELESS)
//.addFilterBefore(new JwtTokenFilter(memberService, secretKey), UsernamePasswordAuthenticationFilter.class)
```
세션 기반 인증 대신 JWT토큰을 사용해서 인증 인가를 구현하기 위해서 STATELESS를 준 부분이다.

필터를 통해 JWT 토큰으로  인증처리를 하기 위해 필터를 등록하고 있으며, 현재는 주석처리 해놓았다.
</details>

- - -
##### 🧐 과정
이제부터 위에서 언급한 3가지 영역의 코드줄을 스프링부트 3.12 버전에 맞춰 직접 작성해야 한다. 
<br>우선 주석 처리된 JWT 필터 부분은 제외하고 작성할 예정.
- - -

```java
package springboot.seed.configuration;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.util.matcher.AntPathRequestMatcher;

@Configuration
@EnableWebSecurity
public class SecurityConfig {
	@Bean
	public SecurityFilterChain securityFilterChain(HttpSecurity httpSecurity) throws Exception {
		return httpSecurity
				.httpBasic(httpBasic -> httpBasic
						.disable())
				.csrf(csrf -> csrf
						.disable())
//				.cors(cors -> cors
//						.configure(httpSecurity))
				.authorizeHttpRequests(authorize -> authorize
						.requestMatchers(new AntPathRequestMatcher("/api/**")).permitAll()
						.requestMatchers(new AntPathRequestMatcher("/api/v1/members/join")).permitAll()
						.requestMatchers(new AntPathRequestMatcher("/api/v1/members/login")).permitAll()
		//      .requestMatchers(AntPathRequestMatcher.antMatcher("/api/**")).permitAll() 생성자 생성 없이 다음과 같은 방법으로도 가능.
						.anyRequest().authenticated())
				.sessionManagement(sessionManagement -> sessionManagement
						.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
				.build();
	}
}
```
> *cors 설정은 하지 않음 (설정법 학습 필요.)
구현 방식의 차이만 있을 뿐, 전체 코드의 내용은 동일하다. (람다 구현으로 변함.)

<br>

- - -
##### 😎 최종코드 
- - -
```java
package springboot.seed.configuration;

import org.springframework.boot.autoconfigure.security.servlet.PathRequest;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.header.writers.frameoptions.XFrameOptionsHeaderWriter;
import org.springframework.security.web.util.matcher.AntPathRequestMatcher;

@Configuration
@EnableWebSecurity
public class SecurityConfig {
	@Bean
	public SecurityFilterChain securityFilterChain(HttpSecurity httpSecurity) throws Exception {
		return httpSecurity
				.httpBasic(httpBasic -> httpBasic
						.disable())
				.csrf(csrf -> csrf
						.disable())
				.headers(header -> header
						//h2-console XFrame 관련 설정. (개발단계)
						.addHeaderWriter(new XFrameOptionsHeaderWriter(XFrameOptionsHeaderWriter.XFrameOptionsMode.SAMEORIGIN)))
				.authorizeHttpRequests(authorize -> authorize
						//h2-console (개발단계 허용)
						.requestMatchers(PathRequest.toH2Console()).permitAll()
						//전체 허용 (개발단계 전체 API 허용)
						.requestMatchers(AntPathRequestMatcher.antMatcher("/api/**")).permitAll()
						//회원 가입 로그인.
						.requestMatchers(AntPathRequestMatcher.antMatcher("/api/v1/members/join")).permitAll()
						.requestMatchers(AntPathRequestMatcher.antMatcher("/api/v1/members/login")).permitAll()
						.anyRequest().authenticated())
				.sessionManagement(sessionManagement -> sessionManagement
						.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
				.build();
	}
}
```
> h2 데이터 베이스 관련 설정까지 해주었다.