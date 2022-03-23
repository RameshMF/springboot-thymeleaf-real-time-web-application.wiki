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