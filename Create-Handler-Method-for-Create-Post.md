# AdminController Change
```java
    @GetMapping(value="/admin/posts/newpost")
    public String newPostForm(Model model) {
        PostDto post = new PostDto();
        model.addAttribute("post", post);
        return "admin/create_post";
    }
```
# AdminLayout.html 
Add links to Create Post and Posts in Header
```html
 <li class="nav-item">
                    <a href="#" class="nav-link" th:href="@{/admin/posts/newpost}">New Post</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#" th:href="@{/admin/posts}" >Posts</a>
                </li>
```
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