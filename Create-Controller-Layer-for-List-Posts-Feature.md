# AdminController
```java
package net.javaguides.springboot.controllers;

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
}
```