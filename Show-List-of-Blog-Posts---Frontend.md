# view_posts.html 
```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:th="http://www.thymeleaf.org"
>
<div th:replace="blog/header :: header"></div>
<body>
<div th:replace="blog/header :: navbar"></div>
<br />
<div class="container mt-5">
    <div class="row mt-5">
            <div class="col-md-9">
                <div th:if="!${postsResponse!=null and !postsResponse.empty}">
                    <h1 class="text-center"> Posts Not Found ..</h1>
                </div>
                <div th:each="post : ${postsResponse}">
                    <div class="card">
                        <div class="card-header">
                            <h3>
                                <a href="#" th:href="@{/post/{postUrl}(postUrl=${post.url})}"
                                   th:text="${post.title}">post title</a>
                            </h3>
                            <div>
                                <i class="fa fa-calendar"></i> <strong
                                    th:text="${#temporals.format(post.createdOn,'dd MMMM yyyy')}">Date</strong>
                                &nbsp;&nbsp;
                            </div>
                        </div>
                        <div class="card-body">
                            <span th:utext="${post.shortDescription}">post shortDescription</span>
                            <a th:href="@{/post/{postUrl}(postUrl=${post.url})}">Read more</a>
                        </div>
                    </div>
                </div>
            </div>
            <div class="col-md-3">
                <div th:replace="blog/search :: search"></div>
            </div>
        <br/>
    </div>
<!--    <ul class="pager">-->
<!--        <li class="next" th:if="${postsResponse.isHasNextPage()}">-->
<!--            <a th:href="@{'/'+${paginationRootUrl+'/'+(postsResponse.currentPageNo + 1) }}">Older &rarr;</a>-->
<!--        </li>-->
<!--        <li class="previous" th:if="${postsResponse.isHasPreviousPage()}">-->
<!--            <a th:href="@{'/'+${paginationRootUrl+'/'+(postsResponse.currentPageNo - 1) }}">&larr; Newer</a>-->
<!--        </li>-->
<!--    </ul>-->
    <br/> <br/>
</div>
<div th:replace="blog/footer :: footer"></div>
</body>
</html>

```