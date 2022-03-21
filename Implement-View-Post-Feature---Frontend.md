# Create view_post.html page
```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:th="http://www.thymeleaf.org"
      xmlns:layout="http://www.ultraq.net.nz/thymeleaf/layout"
      layout:decorate="~{admin/adminLayout}"
>
<head>
  <title>Spring Boot Thymeleaf Blog App</title>
</head>
<body>

<div layout:fragment="content">
  <div class="post">
    <h2 th:text="${post.title}">post title</h2>
    <h4 th:text="${post.shortDescription}">post title</h4>
    <div class="post-short-desc" th:utext="${post.content}">post content</div>
  </div>
</div>
</body>
</html>
```