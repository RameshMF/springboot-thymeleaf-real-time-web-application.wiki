# Design HTML Form for Create Post
```html
<form role="form" method="post" th:action="@{/admin/posts}" th:object="${post}">

                <div class="mb-3">
                    <label for="title"	class="form-label">Title</label>
                    <input type="text"
                           class="form-control"
                           id="title"
                           placeholder="Enter Title"
                           name="title"
                           th:field="*{title}"
                    />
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
                </div>
                <button type="submit" class="btn btn-primary">Submit</button>
            </form>
```
# Complete code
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
    <div class="row col-md-8 offset-md-2">
    <div class="card">
        <div class="card-header">
            <h2 class="text-center">Create Post </h2>
        </div>
        <div class="card-body">

            <form role="form" method="post" th:action="@{/admin/posts}" th:object="${post}">

                <div class="mb-3">
                    <label for="title"	class="form-label">Title</label>
                    <input type="text"
                           class="form-control"
                           id="title"
                           placeholder="Enter Title"
                           name="title"
                           th:field="*{title}"
                    />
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