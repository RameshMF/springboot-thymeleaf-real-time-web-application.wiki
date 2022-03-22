# Add below code snippet after first div:
```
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
      xmlns:layout="http://www.ultraq.net.nz/thymeleaf/layout"
      layout:decorate="~{admin/adminLayout}"
>
<head>
    <title>Spring Boot Thymeleaf Blog App</title>
</head>
<body>

<div layout:fragment="content">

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
    <table class="table table-striped table-hover ">
        <thead>
        <tr>
            <th>#</th>
            <th style="width: 20%">Post Title</th>
            <th style="width: 30%">Post Short Desc</th>
            <th style="width: 10%">Views</th>
            <th style="width: 20%">Post Created On</th>
            <th style="width: 20%">Actions</th>
        </tr>
        </thead>
        <tbody>
        <tr th:each="post,iterStat : ${posts}">
            <td th:text="${iterStat.count}">1</td>
            <td>
                <a th:text="${post.title}" th:href="@{'/'+${post.url}}" target="_blank">title</a>
            </td>
            <td th:text="${post.shortDescription}">shortDescription</td>
            <td th:text="${post.viewCount}">10</td>
            <td th:text="${#temporals.format(post.createdOn,'dd MMM yyyy')}">10-10-2015</td>
            <td>
                <a th:href="@{/admin/posts/{postId}/edit(postId=${post.id})}" class="btn btn-primary">Edit</a>
                <a th:onclick="'javascript:deletePost(\''+ ${post.id} +'\');'" class="btn btn-danger" >Delete</a>
                <a th:href="@{'/'+${post.url}}" target="_blank" class="btn btn-info">View</a>
            </td>
        </tr>
        </tbody>
    </table>
</div>

</body>
</html>
```