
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
