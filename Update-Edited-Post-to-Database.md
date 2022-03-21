# Add Handler method to AdminController
```java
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
```
# Change PostService
```java
    PostDto updatePost(PostDto updatedPost);
```
# Change PostServiceImpl
```
 @Override
    public PostDto updatePost(PostDto updatedPost) {

        Post post = postRepository.findById(updatedPost.getId()).get();

        if(updatedPost.getTitle() != null && !updatedPost.getTitle().isEmpty()){
            post.setTitle(updatedPost.getTitle());
        }

        if(updatedPost.getShortDescription() != null && !updatedPost.getShortDescription().isEmpty()){
            post.setShortDescription(updatedPost.getShortDescription());
        }

        if(updatedPost.getContent() != null && !updatedPost.getContent().isEmpty()){
            post.setContent(updatedPost.getContent());
        }

        return PostConverters.mapToPostDto(postRepository.save(post));
    }
```
# Complete code for AdminController
```java
package net.javaguides.springboot.controllers;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import jakarta.validation.Valid;
import net.javaguides.springboot.dto.PostDto;
import net.javaguides.springboot.services.PostService;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.validation.BindingResult;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;

import java.io.IOException;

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
                             Model model,
                             HttpServletRequest request ) {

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
## Complete code for PostServiceImpl
```java
package net.javaguides.springboot.services.impl;

import net.javaguides.springboot.dto.PostDto;
import net.javaguides.springboot.entities.Post;
import net.javaguides.springboot.mappers.PostConverters;
import net.javaguides.springboot.repositories.PostRepository;
import net.javaguides.springboot.services.PostService;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.stream.Collectors;

@Service
public class PostServiceImpl implements PostService {

    private PostRepository postRepository;

    public PostServiceImpl(PostRepository postRepository) {
        this.postRepository = postRepository;
    }

    @Override
    public List<PostDto> findAllPosts() {
        List<Post> posts = postRepository.findAll();
        return posts.stream().map(PostConverters::mapToPostDto).collect(Collectors.toList());
    }

    @Override
    public PostDto createPost(PostDto post) {
        Post createdPost = postRepository.save(PostConverters.mapToPost(post));
        return PostConverters.mapToPostDto(createdPost);
    }

    @Override
    public PostDto findPostById(Long postId) {
        return PostConverters.mapToPostDto(postRepository.findById(postId).get());
    }

    @Override
    public PostDto updatePost(PostDto updatedPost) {

        Post post = postRepository.findById(updatedPost.getId()).get();

        if(updatedPost.getTitle() != null && !updatedPost.getTitle().isEmpty()){
            post.setTitle(updatedPost.getTitle());
        }

        if(updatedPost.getShortDescription() != null && !updatedPost.getShortDescription().isEmpty()){
            post.setShortDescription(updatedPost.getShortDescription());
        }

        if(updatedPost.getContent() != null && !updatedPost.getContent().isEmpty()){
            post.setContent(updatedPost.getContent());
        }

        return PostConverters.mapToPostDto(postRepository.save(post));
    }
}
```