# Add view post button in Posts Page
```
<a th:href="@{'/'+${post.url}}" target="_blank" class="btn btn-info">View</a>
```

# Add viewPost handler method in AdminController
```
    @GetMapping("/{postUrl}")
    public String showPost(@PathVariable(value="postUrl") String postUrl,
                           Model model,
                           HttpServletRequest request,
                           HttpServletResponse response) throws IOException {
        PostDto postObj = postService.findPostByUrl(postUrl);
       // final PostsResponse postsResponse = postService.findPosts(10);
      //  model.addAttribute("postsResponse",postsResponse);
        model.addAttribute("post", postObj);
       // model.addAttribute("comment",new Comment());

       // this.savePageView(request, postObj.get());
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

## PostServiceImpl
```java
    @Override
    public PostDto findPostByUrl(String postUrl) {
        return PostConverters.mapToPostDto(postRepository.findByUrl(postUrl).get());
    }
```