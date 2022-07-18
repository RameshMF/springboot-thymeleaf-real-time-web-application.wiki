# Create a Delete button in Posts Page
```html
 <a th:onclick="'javascript:deletePost(\''+ ${post.id} +'\');'" class="btn btn-danger" >Delete</a>
```

# Create admin.js file under resources/static/js folder and add the following content
```javascript
function deletePost(postId)
{
	var confirmed = confirm('Are you sure to delete?');
	if(confirmed)
	{
		$.ajax({
		    url:   "/admin/posts/"+postId+"/delete",
		    method: 'delete',
		    success: function(){
		    	window.location = 'posts';
		    }
		});
	}
}
```
# Include JQuery and admin.js in posts.html
```
    <script crossorigin="anonymous"
        integrity="sha256-/xUj+3OJU5yExlq6GSYGSHk7tPXikynS7ogEvDej/m4="
        src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
    <script th:src="@{'/js/admin.js'}"></script>
```
# Complete Code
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
<!--                <a class="btn btn-info" target="_blank" th:href="@{'/'+${post.url}}">View</a>-->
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