# Add view post button in Posts Page
```
 <a class="btn btn-info" th:href="@{/admin/posts/{postUrl}/view(postUrl=${post.url})}">View</a>
```

# Add viewPost handler method in AdminController
```
    @GetMapping("/admin/posts/{postUrl}/view")
    public String viewPost(@PathVariable(value="postUrl") String postUrl,
                           Model model) throws IOException {
        PostDto postObj = postService.findPostByUrl(postUrl);
        model.addAttribute("post", postObj);
        return "admin/view_post";
    }
```
# Service Layer Changes
## PostService
Add findPostByUrl method
```
package net.javaguides.springboot.services;

import net.javaguides.springboot.dto.PostDto;

import java.util.List;

public interface PostService {

    PostDto findPostByUrl(String postUrl);
}
```
## PostServiceImpl
```java
    @Override
    public PostDto findPostByUrl(String postUrl) {
        return PostConverters.mapToPostDto(postRepository.findByUrl(postUrl).get());
    }
```