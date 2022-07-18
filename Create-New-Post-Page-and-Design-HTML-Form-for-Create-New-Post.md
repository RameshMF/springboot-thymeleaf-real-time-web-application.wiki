# 1. Create an HTML file named create_post.html
# 2. Add XML namespace for Thymeleaf at beginning of the document
```
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:th="http://www.thymeleaf.org"
>
```
# 3. Add header fragment to this page
```
<div th:replace="admin/header :: header"></div>
<br /><br />
```
# 4. Design HTML form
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
Let's use th:action attribute to provide link to form using link expression:
```
th:action="@{/admin/posts}"
```
The th:action attribute replaces the HTML action attribute of a <form>. 

Let's use th:object attribute to point to the model object that is sent from the Spring MVC controller.
```
th:object="${post}"
```
The th:object attribute is used to bind the fields of the form to an object.

Let's use expression variable expression to access the model attributes. For example, to access post title:
```
th:field="*{title}"
```
The th:field attribute points to the field name of the model object.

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
<br /><br />
<div>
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
            </div>
        </div>
    </div>
</div>
<br/>
<br/>
</body>
</html>

```