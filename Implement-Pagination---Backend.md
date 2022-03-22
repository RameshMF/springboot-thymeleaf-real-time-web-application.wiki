# Create PostsResponse DTO class
```java
package net.javaguides.springboot.dto;

import lombok.Data;

import java.util.List;

@Data
public class PostsResponse {
    private List<PostDto> posts;
    private int currentPageNo;
    private int totalPages;
    private int totalPosts;
    private boolean hasNextPage;
    private boolean hasPreviousPage;
}
```
# Add PageNo variable to BlogController.viewPosts
```java
    @GetMapping({"","/page/{pageNo}"})
    public String viewPosts(@PathVariable(value="page", required = false) Integer pageNo,
                            Model model) {
        List<PostDto> posts = blogService.findPosts(pageNo);
        model.addAttribute("posts",posts);
        return viewsDir+"view_posts";
    }
``` 
# Add PageNo variable to BlogService.viewPosts
```
package net.javaguides.springboot.services;

import net.javaguides.springboot.dto.PostDto;

import java.util.List;

public interface BlogService {
    List<PostDto> findPosts(Integer pageNo);
}
```
# Add PageNo variable to BlogServiceImpl.viewPosts
```java
    @Override
    public List<PostDto> findPosts(Integer pageNo) {
        List<Post> posts = postRepository.findAll();
        return posts.stream().map(PostConverters::mapToPostDto).collect(Collectors.toList());
    }
```
# Implement Pagination logic in BlogServiceImpl.viewPosts
```java
      @Override
    public PostsResponse findPosts(Integer pageNo) {

        Sort sort = Sort.by(Sort.Direction.DESC, "created_on");
        if(pageNo == null || pageNo < 1) pageNo = 1;

        Pageable pageable = PageRequest.of(pageNo-1, PAGE_SIZE, sort);

        Page<Post> page = postRepository.findAll(pageable);

        PostsResponse postsResponse = new PostsResponse();
        postsResponse.setPosts(page.getContent()
                .stream()
                .map(PostConverters::mapToPostDto)
                .collect(Collectors.toList()));

        postsResponse.setCurrentPageNo(page.getNumber() + 1);
        postsResponse.setTotalPages(page.getTotalPages());
        postsResponse.setTotalPosts(page.getNumberOfElements());
        postsResponse.setHasNextPage(page.hasNext());
        postsResponse.setHasPreviousPage(page.hasPrevious());
        return postsResponse;
    }
```

Complete code for BlogServiceImpl:
```java
package net.javaguides.springboot.services.impl;

import net.javaguides.springboot.dto.PostsResponse;
import net.javaguides.springboot.entities.Post;
import net.javaguides.springboot.mappers.PostConverters;
import net.javaguides.springboot.repositories.PostRepository;
import net.javaguides.springboot.services.BlogService;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
import org.springframework.stereotype.Service;

import java.util.stream.Collectors;

@Service
public class BlogServiceImpl implements BlogService {

    private static final String CREATED_ON = "createdOn";
    private static final Integer PAGE_SIZE = 10;

    private PostRepository postRepository;

    public BlogServiceImpl(PostRepository postRepository) {
        this.postRepository = postRepository;
    }

    @Override
    public PostsResponse findPosts(Integer pageNo) {

        Sort sort = Sort.by(Sort.Direction.DESC, "created_on");
        if(pageNo == null || pageNo < 1) pageNo = 1;

        Pageable pageable = PageRequest.of(pageNo-1, PAGE_SIZE, sort);

        Page<Post> page = postRepository.findAll(pageable);

        PostsResponse postsResponse = new PostsResponse();
        postsResponse.setPosts(page.getContent()
                .stream()
                .map(PostConverters::mapToPostDto)
                .collect(Collectors.toList()));

        postsResponse.setCurrentPageNo(page.getNumber() + 1);
        postsResponse.setTotalPages(page.getTotalPages());
        postsResponse.setTotalPosts(page.getNumberOfElements());
        postsResponse.setHasNextPage(page.hasNext());
        postsResponse.setHasPreviousPage(page.hasPrevious());
        return postsResponse;
    }
}

```
# Change the BlogController for Pagination support
```java
    @GetMapping({"","/page/{pageNo}"})
    public String viewPosts(@PathVariable(value="pageNo", required = false) Integer pageNo,
                            Model model) {
        PostsResponse postsResponse = blogService.findPosts(pageNo);
        model.addAttribute("postsResponse",postsResponse);
        model.addAttribute("paginationRootUrl","page");
        return viewsDir+"view_posts";
    }
```