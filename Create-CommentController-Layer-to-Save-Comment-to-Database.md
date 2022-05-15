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
import org.springframework.validation.BindingResult;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;

import java.io.IOException;
import java.util.Optional;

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
                             @Valid @ModelAttribute("comment") Comment comment,
                             BindingResult result,
                             Model model,
                             HttpServletResponse response) throws IOException {
        PostDto postObj = postService.findPostByUrl(postUrl);
        if(postObj == null)
        {
            response.sendError(HttpServletResponse.SC_NOT_FOUND);
            return null;
        }
        if(result.hasErrors()){
            model.addAttribute("post",postObj);
            model.addAttribute("comment",comment);
            return viewsDir+"viewpost";
        }
        Post postEntity = new Post();
        postEntity.setId(postObj.getId());
        comment.setPost(postEntity);
        commentService.createComment(comment);
        String subject = "A new comment on post :"+postObj.getTitle();
        String content = "Comment :\n"+comment.getContent();
        //emailService.send(subject, content);
        return "redirect:/post/"+postObj.getUrl();
    }
}

```