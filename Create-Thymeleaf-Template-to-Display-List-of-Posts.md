1. Create HTML file - posts.html
2. Add XML namespace - To use Thymeleaf syntax, you should declare this XML namespace at the beginning of the document.
3. Add bootstrap 5 CDN CSS link
4. Here is the complete code

``` html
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

<nav class="navbar navbar-expand-lg navbar-dark bg-dark fixed-top">
    <div class="container-fluid">
        <a class="navbar-brand" href="#">Spring Boot Thymeleaf Blog App</a>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
            <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarSupportedContent">
            <ul class="navbar-nav me-auto mb-2 mb-lg-0">
                <li class="nav-item">
                    <a class="nav-link active" th:href="@{/admin/posts/newpost}" >New Post</a>
                </li>
            </ul>
        </div>
    </div>
</nav>

<div class="container">
    <div class="row">
            <h1> List Blog Posts </h1>
    </div>
    <br/>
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
<!--                <a class="btn btn-primary" th:href="@{/admin/posts/{postId}/edit(postId=${post.id})}">Edit</a>-->
<!--                <a class="btn btn-danger" th:onclick="'javascript:deletePost(\''+ ${post.id} +'\');'">Delete</a>-->
<!--                <a class="btn btn-info" target="_blank" th:href="@{'/'+${post.url}}">View</a>-->
            </td>
        </tr>
        </tbody>
    </table>
</div>
</body>
</html>


```