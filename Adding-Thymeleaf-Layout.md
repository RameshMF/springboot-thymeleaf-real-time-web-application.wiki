# Step 1: Add Layout Dependency
```
		<dependency>
			<groupId>nz.net.ultraq.thymeleaf</groupId>
			<artifactId>thymeleaf-layout-dialect</artifactId>
		</dependency>
```
# Create adminLayout.html
```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:th="http://www.thymeleaf.org"
      xmlns:layout="http://www.ultraq.net.nz/thymeleaf/layout">
<head>
    <meta charset="UTF-8">
    <title>Spring Boot Thymeleaf Blog App</title>
</head>
<body>
<div class="container">
    <div class="row">
        <div class="col-md-12">
            <div layout:fragment="content">
                <!-- Your Page Content Here -->
            </div>
        </div>
    </div>
</div>

<footer class="footer">
    <div class="container">
        <p class="text-center">Java Guides &copy; 2022</p>
    </div>
</footer>
</body>
</html>
```
