# Include create_comment file in view_post file

## Add layout:fragment="content" to create_comment file
```
<div layout:fragment="content">
</div>
```
# add replace tag in view_post page
```
<div>
        <div th:replace="blog/create_comment :: create_comment"></div>
    </div>
```
The complete code:
```
<!DOCTYPE html>
<html layout:decorate="~{blog/mainLayout}"
      xmlns="http://www.w3.org/1999/xhtml"
      xmlns:layout="http://www.ultraq.net.nz/thymeleaf/layout"
      xmlns:th="http://www.thymeleaf.org"
>
<head>
    <title>Spring Boot Thymeleaf Blog App</title>
</head>
<body>

<div layout:fragment="content">
    <div class="post">
        <h2 th:text="${post.title}">post title</h2>
        <div>
            <strong th:text="${#temporals.format(post.createdOn,'dd MMMM yyyy')}">Date</strong>
        </div>
        <hr/>
        <h4 th:text="${post.shortDescription}">post title</h4>
        <hr/>
        <div class="post-short-desc" th:utext="${post.content}">post content</div>
    </div>
    <hr/>
    <div>
        <div th:replace="blog/create_comment :: create_comment"></div>
    </div>
</div>
</body>
</html>
```