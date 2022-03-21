# create a Thymeleaf template named create_post.html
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

           
        </div>
      </div>
    </div>
</div>
<br />
<br />
</body>
</html>

```
