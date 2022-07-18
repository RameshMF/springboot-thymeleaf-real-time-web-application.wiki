
# Check for Dependency
```
                <dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-validation</artifactId>
		</dependency>
```
# 1. Add Validation annotations to PostDto
```java
package net.javaguides.springboot.dto;

import jakarta.validation.constraints.NotEmpty;
import lombok.*;

import java.time.LocalDateTime;

@Setter
@Getter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class PostDto {
    private Long id;

    @NotEmpty
    private String title;
    private String url;

    @NotEmpty
    private String content;

    @NotEmpty
    private String shortDescription;
    private LocalDateTime createdOn;
    private LocalDateTime updatedOn;
    private Long viewCount;
}
```
You can provide custom validation messages:
```
    @NotEmpty(message = "Post title should not be empty")
    private String title;
```
Complete code:
```
package net.javaguides.springboot.dto;

import jakarta.validation.constraints.NotEmpty;
import lombok.*;

import java.time.LocalDateTime;
import java.util.List;

@Setter
@Getter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class PostDto {
    private Long id;

    @NotEmpty(message = "Post title should not be empty")
    private String title;
    private String url;

    @NotEmpty(message = "Post content should not be empty")
    private String content;

    @NotEmpty(message = "Enter post description")
    private String shortDescription;
    private LocalDateTime createdOn;
    private LocalDateTime updatedOn;
    private Long viewCount;
    private List<CommentDto> comments;
}
```

# 2. Add @Valid Annotation
```
    @PostMapping(value="/admin/posts")
    public String createPost(@Valid @ModelAttribute("post") PostDto post,
                             Model model, HttpServletRequest request) {

        String url = getUrl(post.getTitle());
        post.setUrl(url);
        PostDto createdPost = this.postService.createPost(post);
        return "redirect:/admin/posts";
    }
```
# 3. Use BindingResult to Check Errors and Return to UI
```
@PostMapping(value="/admin/posts")
    public String createPost(@Valid @ModelAttribute("post") PostDto post,
                             Model model,
                             HttpServletRequest request,
                             BindingResult result) {

        if(result.hasErrors()){
            model.addAttribute("post",post);
            return "admin/create_post";
        }

        String url = getUrl(post.getTitle());
        post.setUrl(url);
        PostDto createdPost = this.postService.createPost(post);
        return "redirect:/admin/posts";
    }
```
# 4. Display error messages in the form input
```html

                    <p th:if="${#fields.hasErrors('shortDescription')}" class="text-danger"
                       th:errors="*{shortDescription}"></p>
```
Complete code
```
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

            <form role="form" method="post" th:action="@{/admin/posts}" th:object="${post}">

                <div class="mb-3">
                    <label for="title"	class="form-label">Title</label>
                    <input type="text"
                           class="form-control"
                           id="title"
                           placeholder="Enter Title"
                           name="title"
                           th:field="*{title}"
                    />
                    <p th:if="${#fields.hasErrors('title')}" class="text-danger"
                       th:errors="*{title}">
                    </p>
                </div>

                <div class="mb-3">
                    <label for="shortDescription" class="form-label">Short Description</label>
                    <textarea
                            class="form-control"
                            id="shortDescription"
                            placeholder="Enter short Description here"
                            rows="3"
                            name="shortDescription"
                            th:field="*{shortDescription}">
					</textarea>
                    <p th:if="${#fields.hasErrors('shortDescription')}" class="text-danger"
                       th:errors="*{shortDescription}"></p>
                </div>
                <div class="mb-3">
                    <label for="title" class="form-label">Content</label>
                    <textarea
                            class="form-control"
                            id="content"
                            placeholder="Enter content here"
                            rows="15"
                            name="content"
                            th:field="*{content}">
					</textarea>
                    <p th:if="${#fields.hasErrors('content')}" class="text-danger"
                       th:errors="*{content}"></p>
                </div>
                <button type="submit" class="btn btn-primary">Submit</button>
            </form>
        </div></div>
    </div>
</div>
<br />
<br />
</body>
</html>
```