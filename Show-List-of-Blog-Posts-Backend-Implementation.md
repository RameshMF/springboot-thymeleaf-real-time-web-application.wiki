# BlogService Interface
```
package net.javaguides.springboot.services;

import net.javaguides.springboot.dto.PostDto;

import java.util.List;

public interface BlogService {
    List<PostDto> findPosts();
}
```
# BlogServiceImpl Class
```java
package net.javaguides.springboot.services.impl;

import net.javaguides.springboot.dto.PostDto;
import net.javaguides.springboot.entities.Post;
import net.javaguides.springboot.mappers.PostConverters;
import net.javaguides.springboot.repositories.PostRepository;
import net.javaguides.springboot.services.BlogService;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.stream.Collectors;

@Service
public class BlogServiceImpl implements BlogService {

    private PostRepository postRepository;

    public BlogServiceImpl(PostRepository postRepository) {
        this.postRepository = postRepository;
    }

    @Override
    public List<PostDto> findPosts() {
        List<Post> posts = postRepository.findAll();
        return posts.stream().map(PostConverters::mapToPostDto).collect(Collectors.toList());
    }
}
```
# BlogController
```java
package net.javaguides.springboot.controllers;

import net.javaguides.springboot.dto.PostDto;
import net.javaguides.springboot.services.BlogService;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;

import java.util.List;

@Controller
public class BlogController {

    private static final String viewsDir = "blog/";

    private BlogService blogService;

    public BlogController(BlogService blogService) {
        this.blogService = blogService;
    }

    @GetMapping({"/"})
    public String viewPosts(Model model) {
        List<PostDto> postsResponse = blogService.findPosts();
        model.addAttribute("postsResponse",postsResponse);
        return viewsDir+"view_posts";
    }
}
```