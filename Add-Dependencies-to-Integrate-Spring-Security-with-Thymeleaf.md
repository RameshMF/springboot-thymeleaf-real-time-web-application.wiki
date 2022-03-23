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

