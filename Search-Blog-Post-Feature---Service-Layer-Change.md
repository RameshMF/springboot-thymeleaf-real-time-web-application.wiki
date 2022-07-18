# PostService
```java
    List<PostDto> searchPosts(String query);
```
Complete code:
```java
package net.javaguides.springboot.services;

import net.javaguides.springboot.dto.PostDto;

import java.util.List;

public interface PostService {
    List<PostDto> findAllPosts();

    PostDto createPost(PostDto post);

    PostDto findPostById(Long postId);

    PostDto updatePost(PostDto updatedPost);

    void deletePost(Long postId);

    PostDto findPostByUrl(String postUrl);

    List<PostDto> searchPosts(String query);
}
```
# PostServiceImpl
```java
    @Override
    public List<PostDto> searchPosts(String query) {
        if(query != null && query.isEmpty()){
            return findAllPosts();
        }
        List<Post> posts = postRepository.searchPosts(query);
        return posts.stream().map(PostConverter::mapToPostDto).collect(Collectors.toList());
    }
```
Complete code:
```
package net.javaguides.springboot.services.impl;

import net.javaguides.springboot.dto.PostDto;
import net.javaguides.springboot.entities.Post;
import net.javaguides.springboot.mappers.PostConverter;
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
        return posts.stream().map(PostConverter::mapToPostDto).collect(Collectors.toList());
    }

    @Override
    public PostDto createPost(PostDto post) {
        Post createdPost = postRepository.save(PostConverter.mapToPost(post));
        return PostConverter.mapToPostDto(createdPost);
    }

    @Override
    public PostDto findPostById(Long postId) {
        return PostConverter.mapToPostDto(postRepository.findById(postId).get());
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

        post.setCreatedOn(updatedPost.getCreatedOn());

        return PostConverter.mapToPostDto(postRepository.save(post));
    }

    @Override
    public void deletePost(Long postId) {
        postRepository.deleteById(postId);
    }

    @Override
    public PostDto findPostByUrl(String postUrl) {
        return PostConverter.mapToPostDto(postRepository.findByUrl(postUrl).get());
    }

    @Override
    public List<PostDto> searchPosts(String query) {
        if(query != null && query.isEmpty()){
            return findAllPosts();
        }
        List<Post> posts = postRepository.searchPosts(query);
        return posts.stream().map(PostConverter::mapToPostDto).collect(Collectors.toList());
    }
}
```