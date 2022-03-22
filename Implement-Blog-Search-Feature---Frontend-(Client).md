# Add Search HTML code in mainLayout.html file:
```html
<div class="col-md-3">
            <div class="card">
                <div class="card-header">
                    <h3 class="text-center">Blog Search </h3>
                </div>
                <div class="card-body">
                    <div class="form-group">
                        <form class="form-inline" th:action="@{/search}">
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
```
Complete code
```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:th="http://www.thymeleaf.org"
      xmlns:layout="http://www.ultraq.net.nz/thymeleaf/layout">
<head>
    <meta charset="UTF-8">
    <title>Spring Boot Thymeleaf Blog App</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/css/bootstrap.min.css" rel="stylesheet"
          integrity="sha384-EVSTQN3/azprG1Anm3QDgpJLIm9Nao0Yz1ztcQTwFspd3yD65VohhpuuCOmLASjC" crossorigin="anonymous">

</head>
<body>
<nav class="navbar navbar-expand-sm bg-dark navbar-dark fixed-top">
    <div class="container-fluid">
        <div class="navbar-header">
            <h2 class="navbar-brand">Spring Boot Thymeleaf Blog App</h2>
            <button class="navbar-toggler"
                    type="button"
                    data-bs-toggle="collapse"
                    data-bs-target="#navbar-main"
                    aria-controls="navbar-main"
                    aria-expanded="false"
                    aria-label="Toggle navigation">
                <span class="navbar-toggler-icon"></span>
            </button>
        </div>
        <div class="navbar-collapse collapse" id="navbar-main">

            <ul class="navbar-nav me-auto mb-2 mb-lg-0">

                <li class="nav-item">
                    <a href="#" class="nav-link" th:href="@{/admin/posts/newpost}">New Post</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#" th:href="@{/admin/posts}" >Posts</a>
                </li>
            </ul>
        </div>
    </div>
</nav>
<br />
<br />
<br />
<div class="container">
    <div class="row">
        <div class="col-md-9">
            <div layout:fragment="content">
                <!-- Your Page Content Here -->
            </div>
        </div>
        <div class="col-md-3">
            <div class="card">
                <div class="card-header">
                    <h3 class="text-center">Blog Search </h3>
                </div>
                <div class="card-body">
                    <div class="form-group">
                        <form class="form-inline" th:action="@{/search}">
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
    </div>
</div>

<!-- Footer -->
<footer class="text-center text-lg-start bg-light text-muted">
    <!-- Copyright -->
    <div class="text-center p-4" style="background-color: rgba(0, 0, 0, 0.05);">
        © 2022 Copyright:
        <a class="text-reset fw-bold" href="https://www.javaguides.net/">JavaGuides.com</a>
    </div>
    <!-- Copyright -->
</footer>
<!-- Footer -->
<script src="https://code.jquery.com/jquery-3.6.0.min.js" integrity="sha256-/xUj+3OJU5yExlq6GSYGSHk7tPXikynS7ogEvDej/m4="
        crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/@popperjs/core@2.9.2/dist/umd/popper.min.js" integrity="sha384-IQsoLXl5PILFhosVNubq5LC7Qb9DXgDA9i+tQ8Zj3iwWAwPtgFTxbJ8NT4GN1R8p"
        crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/js/bootstrap.min.js" integrity="sha384-cVKIPhGWiC2Al4u+LWgxfKTRIcfu0JTxR+EQDz/bgldoEyl4H0zUF0QKbrJ0EcQF"
        crossorigin="anonymous"></script>
</body>
</html>
```

# Create post_search_results.html file to show searched posts
Copy view_posts.html and remove pagination part:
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
  <div th:each="post : ${postsResponse}">
    <div class="row">
      <div class="col-md-12">
          <div class="card">
              <div class="card-header">
                  <h3>
                      <a href="#" th:href="@{/{postUrl}(postUrl=${post.url})}"
                         th:text="${post.title}">post title</a>
                  </h3>
                  <div>
                      <i class="fa fa-calendar"></i> <strong th:text="${#temporals.format(post.createdOn,'dd MMMM yyyy')}">Date</strong>
                      &nbsp;&nbsp;
                  </div>
              </div>
              <div class="card-body">
                <span th:utext="${post.shortDescription}">post shortDescription</span>
                <a th:href="@{/{postUrl}(postUrl=${post.url})}">Read more</a>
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