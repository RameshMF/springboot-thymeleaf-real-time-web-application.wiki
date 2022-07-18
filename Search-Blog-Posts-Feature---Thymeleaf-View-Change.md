# Change posts Thymeleaf page
```html
    <div class="row">
        <div class="col-md-5">
            <div class="form-group">
                <form class="form-inline" th:action="@{/admin/posts/search}">
                    <div class="input-group">
                        <input type="text" class="form-control" name="query"/>
                        <span class="input-group-btn">
                                          <button class="btn btn-primary" type="submit">Search</button>
                                        </span>
                    </div>
                </form>
            </div>
        </div>
    </div>
    <br />
```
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

<div th:replace="admin/header :: header">

</div>

<div class="container">
    <div class="row">
            <h1> List Blog Posts </h1>
    </div>
    <br/>
    <div class="row">
        <div class="col-md-5">
            <div class="form-group">
                <form class="form-inline" th:action="@{/admin/posts/search}">
                    <div class="input-group">
                        <input type="text" class="form-control" name="query"/>
                        <span class="input-group-btn">
                                          <button class="btn btn-primary" type="submit">Search</button>
                                        </span>
                    </div>
                </form>
            </div>
        </div>
    </div>
    <br />
    <table class="table table-striped table-hover table-bordered">
        <thead class = "table-dark">
        <tr>
            <th style="width: 10%">#</th>
            <th style="width: 20%">Post Title</th>
            <th style="width: 30%">Post Short Desc</th>
            <th style="width: 20%">Post Created On</th>
            <th style="width: 20%">Actions</th>
        </tr>
        </thead>
        <tbody>
        <tr th:each="post,iterStat : ${posts}">
            <td th:text="${iterStat.count}">1</td>
            <td th:text="${post.title}">title</td>
            <td th:text="${post.shortDescription}">shortDescription</td>
            <td th:text="${#temporals.format(post.createdOn,'dd MMM yyyy')}">10-10-2015</td>
            <td>
                <a class="btn btn-primary" th:href="@{/admin/posts/{postId}/edit(postId=${post.id})}">Edit</a>
                <a class="btn btn-danger" th:onclick="'javascript:deletePost(\''+ ${post.id} +'\');'">Delete</a>
                <a class="btn btn-info" th:href="@{/admin/posts/{postUrl}/view(postUrl=${post.url})}">View</a>
            </td>
        </tr>
        </tbody>
    </table>
</div>
    <script crossorigin="anonymous"
        integrity="sha256-/xUj+3OJU5yExlq6GSYGSHk7tPXikynS7ogEvDej/m4="
        src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
    <script th:src="@{'/js/admin.js'}"></script>
</body>
</html>
```