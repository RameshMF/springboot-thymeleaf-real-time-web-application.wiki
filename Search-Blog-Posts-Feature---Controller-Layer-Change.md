# Add searchPosts Method handler in AdminController
```java
    @GetMapping("/admin/posts/search")
    public String searchPosts(@RequestParam(value="query", defaultValue="") String query,
                              Model model) {
        List<PostDto> posts = postService.searchPosts(query);
        model.addAttribute("posts",posts);
        return "admin/posts";
    }
```
Complete code
```
package net.javaguides.springboot.controllers;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import jakarta.validation.Valid;
import net.javaguides.springboot.dto.CommentDto;
import net.javaguides.springboot.dto.PostDto;
import net.javaguides.springboot.services.PostService;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.validation.BindingResult;
import org.springframework.web.bind.annotation.*;

import java.io.IOException;
import java.util.List;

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

    @PostMapping(value="/admin/posts")
    public String createPost(@Valid @ModelAttribute("post") PostDto post,
                             BindingResult result,
                             Model model) {

        if(result.hasErrors()){
            model.addAttribute("post",post);
            return "admin/create_post";
        }

        String url = getUrl(post.getTitle());
        post.setUrl(url);
        PostDto createdPost = this.postService.createPost(post);
        return "redirect:/admin/posts";
    }

    @GetMapping("/admin/posts/{postId}/edit")
    public String editPostForm(@PathVariable("postId") Long postId,
                               HttpServletResponse response,
                               Model model) throws IOException {
        PostDto post = postService.findPostById(postId);
        model.addAttribute("post", post);
        return "admin/edit_post";
    }

    @PostMapping("/admin/posts/{postId}")
    public String updatePost(@PathVariable("postId") Long postId,
                             @Valid @ModelAttribute("post") PostDto post,
                             BindingResult result,
                             Model model,
                             HttpServletRequest request,
                             HttpServletResponse response) throws IOException {

        if(result.hasErrors()){
            model.addAttribute("post",post);
            return "admin/edit_post";
        }
        PostDto updatedPost = this.postService.updatePost(post);
        return "redirect:/admin/posts";
    }

    @ResponseBody
    @DeleteMapping("/admin/posts/{postId}/delete")
    public String deletePost(@PathVariable("postId") Long postId)
    {
        postService.deletePost(postId);
        System.out.println("inside delete handler");
        return "success";
    }

    @GetMapping("/admin/posts/search")
    public String searchPosts(@RequestParam(value="query", defaultValue="") String query,
                              Model model) {
        List<PostDto> posts = postService.searchPosts(query);
        model.addAttribute("posts",posts);
        return "admin/posts";
    }

    @GetMapping("/admin/posts/{postUrl}/view")
    public String viewPost(@PathVariable(value="postUrl") String postUrl,
                           Model model) throws IOException {
        PostDto postObj = postService.findPostByUrl(postUrl);
        model.addAttribute("post", postObj);
        return "admin/view_post";
    }

    private static String getUrl(String postTitle)
    {
        String title = postTitle.trim().toLowerCase();
        String url = title.replaceAll("\\s+", "-");
        url = url.replaceAll("[^A-Za-z0-9]", "-");
        url = url.replaceAll("-+", "-");
        return url;
    }
}
```