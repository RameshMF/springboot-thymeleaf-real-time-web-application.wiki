# Copy create_post.html file code
create_post code is almost same as edit post

# Change Page Header
```
                <h2 class="text-center">Edit Post </h2>
```
# Change form action URL
```
<form role="form" method="post" th:action="@{/admin/posts/{postId}(postId=${post.id})}" th:object="${post}">
```
# Add Hidden Form Fields
```
                    <input type="hidden" class="form-control" th:field="*{id}"/>
                    <input type="hidden" class="form-control" th:field="*{url}"/>
                    <input type="hidden" class="form-control" th:field="*{createdOn}"/>
```
# Complete code
```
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
    <div class="row col-md-8 offset-md-2">
        <div class="card">
            <div class="card-header">
                <h2 class="text-center">Edit Post </h2>
            </div>
            <div class="card-body">

                <form role="form" method="post" th:action="@{/admin/posts/{postId}(postId=${post.id})}" th:object="${post}">
                    <input type="hidden" class="form-control" th:field="*{id}"/>
                    <input type="hidden" class="form-control" th:field="*{url}"/>
                    <input type="hidden" class="form-control" th:field="*{createdOn}"/>
                    <div class="mb-3">
                        <label for="title"	class="form-label">Title</label>
                        <input type="text"
                               class="form-control"
                               id="title"
                               placeholder="Enter Title"
                               name="title"
                               th:field="*{title}"
                        />
                        <p th:if="${#fields.hasErrors('title')}"
                           th:errors="*{title}">
                        </p>
                    </div>

                    <div class="mb-3">
                        <label for="shortDescription" class="form-label">Short Description</label>
                        <textarea
                                class="form-control"
                                id="shortDescription"
                                placeholder="Enter short Description here"
                                rows="3"
                                name="shortDescription"
                                th:field="*{shortDescription}">
					</textarea>
                        <p th:if="${#fields.hasErrors('shortDescription')}"
                           th:errors="*{shortDescription}"></p>
                    </div>
                    <div class="mb-3">
                        <label for="title" class="form-label">Content</label>
                        <textarea
                                class="form-control"
                                id="content"
                                placeholder="Enter content here"
                                rows="15"
                                name="content"
                                th:field="*{content}">
					</textarea>
                        <p th:if="${#fields.hasErrors('content')}"
                           th:errors="*{content}"></p>
                    </div>
                    <button type="submit" class="btn btn-primary">Submit</button>
                </form>
            </div></div>
    </div>
</div>
<br />
<br />
</body>
</html>
```