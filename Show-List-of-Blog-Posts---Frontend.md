# view_posts.html 
```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:th="http://www.thymeleaf.org"
      xmlns:layout="http://www.ultraq.net.nz/thymeleaf/layout"
      layout:decorate="~{blog/mainLayout}"
>
<head>
  <title>Spring Boot Thymeleaf Blog App</title>
</head>
<body>
<div layout:fragment="content">
  <div th:each="post : ${posts}">
    <div class="row">
      <div class="col-md-12">
          <div class="card">
              <div class="card-header">
                  <h3>
                      <a href="#" th:text="${post.title}">post title</a>
                  </h3>
                  <div>
                      <i class="fa fa-calendar"></i> <strong th:text="${#temporals.format(post.createdOn,'dd MMMM yyyy')}">Date</strong>
                      &nbsp;&nbsp;
                  </div>
              </div>
              <div class="card-body">
                <span th:utext="${post.shortDescription}">post shortDescription</span>
                <a href="#">Read more</a>
              </div>
        </div>
    </div>
  </div>
      <br />
</div>
    <br /> <br />
</div>
</body>
</html>

```