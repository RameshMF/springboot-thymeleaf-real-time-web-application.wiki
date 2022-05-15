# Create CommentController Layer for for Create Comment Feature
```java
package net.javaguides.springboot.controllers;

import net.javaguides.springboot.dto.CommentDto;
import net.javaguides.springboot.dto.PostDto;
import net.javaguides.springboot.services.CommentService;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class CommentController {

    private static final String viewsDir = "blog/";

    private CommentService commentService;

    public CommentController(CommentService commentService) {
        this.commentService = commentService;
    }

    @GetMapping(value="/post/comment/newcomment")
    public String newPostForm(Model model) {
        CommentDto comment = new CommentDto();
        model.addAttribute("comment", comment);
        return viewsDir + "create_comment";
    }
}
```