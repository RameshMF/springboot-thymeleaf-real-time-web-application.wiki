# 1. Add Validation annotations to CommentDto
```
package net.javaguides.springboot.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotEmpty;
import lombok.*;

import java.time.LocalDateTime;

@Setter
@Getter
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class CommentDto {
    private Long id;

    @NotEmpty
    private String name;

    @NotEmpty(message = "Email should not ne null or empty")
    @Email
    private String email;

    @NotEmpty(message = "Message body should not be null or empty")
    private String content;
    private LocalDateTime createdOn;
    private LocalDateTime updatedOn;
}

```
# 2. Add @Valid Annotation to the handler method
```java
@PostMapping("/{postUrl}/comments")
    public String addComment(@PathVariable(value="postUrl") String postUrl,
                             @Valid @ModelAttribute("comment") CommentDto commentDto,
                             Model model) {

        PostDto postObj = postService.findPostByUrl(postUrl);

        Post postEntity = new Post();
        postEntity.setId(postObj.getId());

        Comment comment = new Comment();
        comment.setName(commentDto.getName());
        comment.setEmail(commentDto.getEmail());
        comment.setContent(commentDto.getContent());
        comment.setPost(postEntity);
        commentService.createComment(comment);
        return "redirect:/post/"+postObj.getUrl();
    }
```
# 3. Use BindingResult to Check Errors and Return to UI
```java
 @PostMapping("/{postUrl}/comments")
    public String addComment(@PathVariable(value="postUrl") String postUrl,
                             @Valid @ModelAttribute("comment") CommentDto commentDto,
                             BindingResult result,
                             Model model) {

        PostDto postObj = postService.findPostByUrl(postUrl);

        if(result.hasErrors()){
            model.addAttribute("post",postObj);
            model.addAttribute("comment",commentDto);
            return viewsDir+"view_post";
        }

        Post postEntity = new Post();
        postEntity.setId(postObj.getId());

        Comment comment = new Comment();
        comment.setName(commentDto.getName());
        comment.setEmail(commentDto.getEmail());
        comment.setContent(commentDto.getContent());
        comment.setPost(postEntity);
        commentService.createComment(comment);
        return "redirect:/post/"+postObj.getUrl();
    }
```
# 4. Display error messages in the form of input
```
 <p style="color:red;" th:if="${#fields.hasErrors('name')}" th:errors="*{name}">Incorrect data</p>
```
Complete code
```
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:th="http://www.thymeleaf.org">
<head>
    <title>Spring Boot Thymeleaf Blog App</title>
</head>
<body>
<div th:fragment="create_comment">
    <div class="card">
        <div class="card-header">
            <h2>Leave a comment</h2>
        </div>
        <div class="card-body">
            <form class="form"
                  method="post"
                  th:action="@{/{postUrl}/comments(postUrl=${post.url})}"
                  th:object="${comment}">

                <div class="row">
                    <div class="mb-3 col-md-5">
                        <input class="form-control"
                               id="name"
                               name="name"
                               placeholder="Enter Name"
                               th:field="*{name}" type="text"
                        />
                        <p style="color:red;" th:if="${#fields.hasErrors('name')}" th:errors="*{name}">Incorrect data</p>
                    </div>
                </div>

                <div class="row">
                    <div class="mb-3 col-md-5">
                        <input class="form-control"
                               id="email"
                               name="email"
                               placeholder="Enter email"
                               th:field="*{email}"
                               type="email"
                        />
                        <p style="color:red;" th:if="${#fields.hasErrors('email')}" th:errors="*{email}">Incorrect data</p>
                    </div>
                </div>

                <div class="row">
                    <div class="mb-3 col-md-10">
						<textarea class="form-control"
                                  id="content"
                                  name="content"
                                  placeholder="Enter comment"
                                  rows="8"
                                  th:field="*{content}">
						</textarea>
                        <p style="color:red;" th:if="${#fields.hasErrors('content')}" th:errors="*{content}">Incorrect data</p>
                    </div>
                </div>

                <div class="row">
                    <div class="form-group col-md-5">
                        <button class="btn btn-primary" type="submit">Submit</button>
                    </div>
                </div>
            </form>
        </div>
    </div>
</div>
</body>
</html>

```
