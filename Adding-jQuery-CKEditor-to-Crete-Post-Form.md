# Add JQuery to create_post.html
```
<script crossorigin="anonymous"
        integrity="sha256-/xUj+3OJU5yExlq6GSYGSHk7tPXikynS7ogEvDej/m4="
        src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
<script src="https://cdn.ckeditor.com/4.18.0/standard/ckeditor.js"></script>
```
# Include the <script> element loading CKEditor 4 in your page.
```
<script src="https://cdn.ckeditor.com/4.18.0/standard/ckeditor.js"></script>
```
## Use the CKEDITOR.replace() method to replace the existing <textarea> element with CKEditor 4.
```
<script>
     CKEDITOR.replace( 'content' );
</script>
```
# Complete code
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
    <div class="row col-md-8 offset-md-2">
        <div class="card">
            <div class="card-header">
                <h2 class="text-center">Create Post </h2>
            </div>
            <div class="card-body">

                <form method="post" role="form" th:action="@{/admin/posts}" th:object="${post}">

                    <div class="mb-3">
                        <label class="form-label" for="title">Title</label>
                        <input class="form-control"
                               id="title"
                               name="title"
                               placeholder="Enter Title"
                               th:field="*{title}"
                               type="text"
                        />
                        <p th:errors="*{title}" class="text-danger"
                           th:if="${#fields.hasErrors('title')}">
                        </p>
                    </div>

                    <div class="mb-3">
                        <label class="form-label" for="shortDescription">Short Description</label>
                        <textarea
                                class="form-control"
                                id="shortDescription"
                                name="shortDescription"
                                placeholder="Enter short Description here"
                                rows="3"
                                th:field="*{shortDescription}">
					</textarea>
                        <p th:errors="*{shortDescription}" class="text-danger"
                           th:if="${#fields.hasErrors('shortDescription')}"></p>
                    </div>
                    <div class="mb-3">
                        <label class="form-label" for="title">Content</label>
                        <textarea
                                class="form-control"
                                id="content"
                                name="content"
                                placeholder="Enter content here"
                                rows="15"
                                th:field="*{content}">
					</textarea>
                        <p th:errors="*{content}" class="text-danger"
                           th:if="${#fields.hasErrors('content')}"></p>
                    </div>
                    <button class="btn btn-primary" type="submit">Submit</button>
                </form>
            </div>
        </div>
    </div>
</div>
<br/>
<br/>
<script crossorigin="anonymous"
        integrity="sha256-/xUj+3OJU5yExlq6GSYGSHk7tPXikynS7ogEvDej/m4="
        src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
<script src="https://cdn.ckeditor.com/4.18.0/standard/ckeditor.js"></script>
<script>
     CKEDITOR.replace( 'content' );
</script>
</body>
</html>

```