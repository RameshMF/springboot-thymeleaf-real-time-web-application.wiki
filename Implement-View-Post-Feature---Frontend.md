# Create view_post.html page
1. Add the XML namespace
2. Add bootstrap CSS link in header
3. Add header fragment in the body tag

Complete code:
```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:th="http://www.thymeleaf.org"
>
<div th:replace="admin/header :: header"></div>
<body>
<div th:replace="admin/header :: navbar"></div>
<br /><br /><br />
<div>
  <div class="container">
    <div class="row">
      <div class="col-md-8 offset-md-2">
        <div class="post">
          <h2 th:text="${post.title}">post title</h2>
          <hr/>
          <h4 th:text="${post.shortDescription}">post title</h4>
          <hr/>
          <div class="post-short-desc" th:utext="${post.content}">post content</div>
        </div>
      </div>
    </div>
  </div>
</div>
<div th:replace="admin/footer :: footer"></div>
</body>
</html>
```