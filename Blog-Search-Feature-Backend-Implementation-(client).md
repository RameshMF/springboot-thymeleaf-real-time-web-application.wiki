# Add searchPosts in BlogController

Inject PostService before writing below handler method:
```
    @GetMapping("/page/search")
    public String searchPosts(@RequestParam(value="query", defaultValue="") String query,
                              Model model) {
        List<PostDto> postsResponse = postService.searchPosts(query);
        model.addAttribute("postsResponse",postsResponse);
        return viewsDir+"view_posts";
    }
```

complete code:
```
package net.javaguides.springboot.controllers;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import net.javaguides.springboot.dto.CommentDto;
import net.javaguides.springboot.dto.PostDto;
import net.javaguides.springboot.dto.PostsResponse;
import net.javaguides.springboot.services.BlogService;
import net.javaguides.springboot.services.PostService;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestParam;

import java.io.IOException;
import java.util.List;

@Controller
public class BlogController {

    private static final String viewsDir = "blog/";

    private BlogService blogService;

    private PostService postService;

    public BlogController(BlogService blogService, PostService postService) {
        this.blogService = blogService;
        this.postService = postService;
    }

//    @GetMapping("/")
//    public String viewPosts1(@PathVariable(value="pageNo", required = false) Integer pageNo,
//                            Model model) {
//        PostsResponse postsResponse = blogService.findPosts(pageNo);
//        model.addAttribute("postsResponse",postsResponse);
//        model.addAttribute("paginationRootUrl","page");
//        return viewsDir+"view_posts";
//    }

    @GetMapping({"/"})
    public String viewPosts(Model model) {
        List<PostDto> postsResponse = blogService.findPosts();
        model.addAttribute("postsResponse",postsResponse);
        //model.addAttribute("paginationRootUrl","page");
        return viewsDir+"view_posts";
    }

    @GetMapping("/post/{postUrl}")
    public String showPost(@PathVariable(value="postUrl") String postUrl,
                           Model model,
                           HttpServletRequest request,
                           HttpServletResponse response) throws IOException {
        PostDto postObj = postService.findPostByUrl(postUrl);
        // final PostsResponse postsResponse = postService.findPosts(10);
        //  model.addAttribute("postsResponse",postsResponse);
        model.addAttribute("post", postObj);

        CommentDto comment = new CommentDto();
        model.addAttribute("comment", comment);
        // model.addAttribute("comment",new Comment());

        // this.savePageView(request, postObj.get());
        return "blog/view_post";
    }

    @GetMapping("/page/search")
    public String searchPosts(@RequestParam(value="query", defaultValue="") String query,
                              Model model) {
        List<PostDto> postsResponse = postService.searchPosts(query);
        model.addAttribute("postsResponse",postsResponse);
        return viewsDir+"view_posts";
    }
}
```
