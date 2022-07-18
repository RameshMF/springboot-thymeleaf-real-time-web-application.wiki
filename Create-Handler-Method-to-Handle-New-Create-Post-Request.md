# Step 1: Add link to create new post
Open header.html file, sdd links to Create Post and Posts in Header
```html
 <li class="nav-item">
                    <a href="#" class="nav-link" th:href="@{/admin/posts/newpost}">New Post</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#" th:href="@{/admin/posts}" >Posts</a>
                </li>
```
Complete code:
```
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:th="http://www.thymeleaf.org"
>
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
<nav class="navbar navbar-expand-lg navbar-dark bg-dark fixed-top" th:fragment="header">
    <div class="container-fluid">
        <a class="navbar-brand" href="#">Spring Boot Thymeleaf Blog App</a>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
            <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarSupportedContent">
            <ul class="navbar-nav me-auto mb-2 mb-lg-0">
                <li class="nav-item">
                    <a class="nav-link active" th:href="@{/admin/posts}" >Posts</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link active" th:href="@{/admin/posts/newpost}" >New Post</a>
                </li>
            </ul>
        </div>
    </div>
</nav>
</body>
</html>
```


# Step 2: Create handler method to handle create new post request
```java
    @GetMapping(value="/admin/posts/newpost")
    public String newPostForm(Model model) {
        PostDto post = new PostDto();
        model.addAttribute("post", post);
        return "admin/create_post";
    }
```
Empty PostDto model object to represent the information in the form.

We use the PostDto model in HTML form to store form data.

# Complete AdminController Code
```java
package net.javaguides.springboot.controllers;

import net.javaguides.springboot.dto.PostDto;
import net.javaguides.springboot.services.PostService;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class AdminController {

    private PostService postService;

    public AdminController(PostService postService) {
        this.postService = postService;
    }

    @GetMapping("/admin/posts")
    public String posts(Model model)
    {
        model.addAttribute("posts", postService.findAllPosts());
        return "admin/posts";
    }

    @GetMapping(value="/admin/posts/newpost")
    public String newPostForm(Model model) {
        PostDto post = new PostDto();
        model.addAttribute("post", post);
        return "admin/create_post";
    }
}
```