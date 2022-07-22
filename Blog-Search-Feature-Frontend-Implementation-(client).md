# create search.html
Add search fragment in search.html file
```html
<!DOCTYPE html>
<html lang="en"
    xmlns:th="http://www.thymeleaf.org"
>
<body>
<div class="card" th:fragment="search">
    <div class="card-header">
        <h3 class="text-center">Blog Search </h3>
    </div>
    <div class="card-body">
        <div class="form-group">
            <form class="form-inline" th:action="@{/page/search}">
                <div class="input-group">
                    <input class="form-control" name="query" type="text"/>
                    <span class="input-group-btn">
                                          <button class="btn btn-primary" type="submit">Search</button>
                                        </span>
                </div>
            </form>
        </div>
    </div>
</div>
</body>
</html>
```
# Add search fragment in view_posts and view_post pages
## view_posts
```
            <div class="col-md-3">
                <div th:replace="blog/search :: search"></div>
            </div>
```
Complete code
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
## view_post
```
            <div class="col-md-3">
                <div th:replace="blog/search :: search"></div>
            </div>
```
Complete code:
```
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:th="http://www.thymeleaf.org"
>
<div th:replace="blog/header :: header"></div>
<body>
<div th:replace="blog/header :: navbar"></div>
<br /><br /><br />
<div class="container">
    <div class="row">
        <div class="col-md-9">
            <div class="post">
                <h2 th:text="${post.title}">post title</h2>
                <div>
                    <strong th:text="${#temporals.format(post.createdOn,'dd MMMM yyyy')}">Date</strong>
                </div>
                <hr/>
                <h4 th:text="${post.shortDescription}">post title</h4>
                <hr/>
                <div class="post-short-desc" th:utext="${post.content}">post content</div>
            </div>            
        </div>
        <div class="col-md-3">
            <div th:replace="blog/search :: search"></div>
        </div>
    </div>
</div>
<div th:replace="blog/footer :: footer"></div>
</body>
</html>
```