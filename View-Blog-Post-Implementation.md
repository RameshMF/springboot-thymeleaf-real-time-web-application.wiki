# BlogController Change
```java
    @GetMapping("/post/{postUrl}")
    public String showPost(@PathVariable(value="postUrl") String postUrl,
                           Model model,
                           HttpServletRequest request,
                           HttpServletResponse response) throws IOException {
        PostDto postObj = postService.findPostByUrl(postUrl);
        model.addAttribute("post", postObj);
        return "blog/view_post";
    }
```
# Copy paste view_post.html from admin and change layout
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
  <div class="post">
    <h2 th:text="${post.title}">post title</h2>
    <div>
      <strong th:text="${#temporals.format(post.createdOn,'dd MMMM yyyy')}">Date</strong>
    </div>
    <hr />
    <h4 th:text="${post.shortDescription}">post title</h4> <hr />
    <div class="post-short-desc" th:utext="${post.content}">post content</div>
  </div>
</div>
</body>
</html>
```
# Add links to the view_posts page
```
 <a href="#" th:href="@{/{postUrl}(postUrl=${post.url})}"
                         th:text="${post.title}">post title</a>
```
```
<a th:href="@{/{postUrl}(postUrl=${post.url})}">Read more</a>
```

Complete code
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
