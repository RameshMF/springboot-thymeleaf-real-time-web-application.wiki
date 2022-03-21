# PostService
```java
package net.javaguides.springboot.services;

import net.javaguides.springboot.dto.PostDto;

import java.util.List;

public interface PostService {
    List<PostDto> findAllPosts();
}
```

# PostServiceImpl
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
}
```