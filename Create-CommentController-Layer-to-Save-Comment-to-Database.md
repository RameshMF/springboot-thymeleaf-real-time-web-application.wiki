```java
package net.javaguides.springboot.controllers;

import jakarta.servlet.http.HttpServletResponse;
import jakarta.validation.Valid;
import net.javaguides.springboot.dto.CommentDto;
import net.javaguides.springboot.dto.PostDto;
import net.javaguides.springboot.entities.Comment;
import net.javaguides.springboot.entities.Post;
import net.javaguides.springboot.services.CommentService;
import net.javaguides.springboot.services.PostService;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;

@Controller
public class CommentController {

    private static final String viewsDir = "blog/";

    private CommentService commentService;

    private PostService postService;

    public CommentController(CommentService commentService, PostService postService) {
        this.commentService = commentService;
        this.postService = postService;
    }

    @PostMapping("/{postUrl}/comments")
    public String addComment(@PathVariable(value="postUrl") String postUrl,
                             @ModelAttribute("comment") CommentDto commentDto,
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
}

```