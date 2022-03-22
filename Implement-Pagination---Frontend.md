# Add Pagination HTML code in view_posts.html page
Add below code snippet before last closing div:
```
    <ul class="pager">
        <li class="next" th:if="${postsResponse.isHasNextPage()}">
            <a th:href="@{'/'+${paginationRootUrl+'/'+(postsResponse.currentPageNo + 1) }}">Older &rarr;</a>
        </li>
        <li class="previous" th:if="${postsResponse.isHasPreviousPage()}">
            <a th:href="@{'/'+${paginationRootUrl+'/'+(postsResponse.currentPageNo - 1) }}">&larr; Newer</a>
        </li>
    </ul>
    <br /> <br />
```
complete code:
```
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
  <div th:each="post : ${postsResponse.posts}">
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
    <ul class="pager">
        <li class="next" th:if="${postsResponse.isHasNextPage()}">
            <a th:href="@{'/'+${paginationRootUrl+'/'+(postsResponse.currentPageNo + 1) }}">Older &rarr;</a>
        </li>
        <li class="previous" th:if="${postsResponse.isHasPreviousPage()}">
            <a th:href="@{'/'+${paginationRootUrl+'/'+(postsResponse.currentPageNo - 1) }}">&larr; Newer</a>
        </li>
    </ul>
    <br /> <br />
</div>
</body>
</html>
```