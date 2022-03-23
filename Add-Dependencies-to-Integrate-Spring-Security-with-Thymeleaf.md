# Use this dependency for spring boot 3 and spring framework 6
```
                <dependency>
			<groupId>org.thymeleaf.extras</groupId>
			<artifactId>thymeleaf-extras-springsecurity6</artifactId>
			<version>3.1.0.M1</version>
		</dependency>
```
thymeleaf-extras-springsecurity6 works for spring boot 3 and spring 6

don't use thymeleaf-extras-springsecurity5 for spring boot 3+

# Spring Security Dialect

Spring Security Dialect is a Thymeleaf extras module that, naturally, helps integrate both of these together.

The Spring Security dialect allows us to conditionally display content based on user roles, permissions or other security expressions. It also gives us access to the Spring Authentication object.

# Understanding sec:authorize

Simply put, we use sec:authorize attribute to control displayed content.

For example, if we want to only show content to a user with the role USER – we can do: `<div sec:authorize=”hasRole(‘USER')”>`.

And, if we want to broaden the access to all authenticated users we can use the following expression:
```
<div sec:authorize=”isAuthenticated()”>.
```
# Understanding sec:authentication
The Spring Security Authentication interface exposes useful methods concerning the authenticated principal or authentication request.

To access an authentication object withing Thymeleaf, we can simply use `<div sec:authentication=”name”> or <div sec:authentication=”principal.authorities”>`.

The former gives us access to the name of the authenticated user, the later allows us to access roles of the authenticated user.

# Reference link
[https://www.baeldung.com/spring-security-thymeleaf](https://www.baeldung.com/spring-security-thymeleaf)