# Create view_post.html page
1. Add the XML namespace
2. Add bootstrap CSS link in header
3. Add header fragment in the body tag

Complete code:
```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:th="http://www.thymeleaf.org"
>
<head>
    <title>Spring Boot Thymeleaf Blog App</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/css/bootstrap.min.css"
          rel="stylesheet"
          integrity="sha384-EVSTQN3/azprG1Anm3QDgpJLIm9Nao0Yz1ztcQTwFspd3yD65VohhpuuCOmLASjC"
          crossorigin="anonymous">
</head>
<body>
<div th:replace="admin/header :: header"></div>
<br /><br /><br />
<div>
    <div class="container">
        <div class="row">
            <div class="col-md-12">
    <div class="post">
        <h2 th:text="${post.title}">post title</h2>
        <hr/>
        <h4 th:text="${post.shortDescription}">post title</h4>
        <hr/>
        <div class="post-short-desc" th:utext="${post.content}">post content</div>
    </div>
            </div>
        </div>
    </div>
</div>
</body>
</html>
```