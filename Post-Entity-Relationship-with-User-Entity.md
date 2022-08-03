# Add createdBy field in Post
```
    @ManyToOne
    @JoinColumn(name = "created_by", nullable = false)
    private User createdBy;
```
# Drop all the tables from database
# Create SecurityUtils to getCurrentUser()
```java
package net.javaguides.springboot.util;

import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.User;

public class SecurityUtils {
    public static User getCurrentUser() {

        Object principal = SecurityContextHolder.getContext().getAuthentication().getPrincipal();
        if (principal instanceof User) {
            return (User) principal;
        }
        return null;
    }
}
```
# PostServiceImpl - change createPost method
First, Inject UserRepository
```java
    @Override
    public void createPost(PostDto postDto) {
        Post post = PostMapper.mapToPost(postDto);
        String email = SecurityUtils.getCurrentUser().getUsername();
        User createdBy = userRepository.findByEmail(email);
        post.setCreatedBy(createdBy);
        postRepository.save(post);
    }
```
Test create post feature and show in database
# PostServiceImpl - change createPost method
```java
    @Override
    public void updatePost(PostDto postDto) {
        Post post = PostMapper.mapToPost(postDto);
        String email = SecurityUtils.getCurrentUser().getUsername();
        User createdBy = userRepository.findByEmail(email);
        post.setCreatedBy(createdBy);
        postRepository.save(post);
    }
```
# 4. Create GetPostsByUser Method to List Only LoggedIn User Posts
## PostRepository
```java
    @Query(value = "select * from posts p " +
            "where p.created_by =:id", nativeQuery = true)
    List<Post> getPostsByUser(@Param("id") Long userId);
```
## PostServiceImpl
```java
    @Override
    public List<PostDto> findPostsByUser() {
        String email = SecurityUtils.getCurrentUser().getUsername();
        User createdBy = userRepository.findByEmail(email);
        Long userId = createdBy.getId();
        List<Post> posts = postRepository.getPostsByUser(userId);
        return posts.stream().map(PostMapper::mapToPostDto)
                .collect(Collectors.toList());
    }
```
## Call above method in PostController