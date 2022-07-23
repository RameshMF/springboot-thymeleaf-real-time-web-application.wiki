# Add below code above replace attribute
```html
        <h3>Comments:</h3>
        <div class="well" th:if="${post.comments == null || post.comments.isEmpty()}">
            <p><strong> No comments yet!</strong></p>
        </div>
        <div th:each="comment : ${post.comments}">
            <div class="well comment">
                <p><b>Name : </b><strong th:text="${comment.name}">name</strong></p>
                <p><b>Date: </b><span th:text="${#temporals.format(comment.createdOn,'dd MMMM yyyy')}"></span></p>
                <p th:text="${comment.content}">content</p>
            </div>
        </div>
```
# Complete code
```html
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
        <h3>Comments:</h3>
        <div class="well" th:if="${post.comments == null || post.comments.isEmpty()}">
            <p><strong> No comments yet!</strong></p>
        </div>
        <div th:each="comment : ${post.comments}">
            <div class="well comment">
                <p><b>Name : </b><strong th:text="${comment.name}">name</strong></p>
                <p><b>Date: </b><span th:text="${#temporals.format(comment.createdOn,'dd MMMM yyyy')}"></span></p>
                <p th:text="${comment.content}">content</p>
            </div>
        </div>
        <div th:replace="blog/create_comment :: create_comment"></div>
    </div>
</div>
</body>
</html>
```