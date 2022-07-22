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
# Add searchPosts method in PostService
```
public interface PostService {
    List<PostDto> searchPosts(String query);
}
```
# Add searchPosts method implementation in PostServiceImpl class
```java
    @Override
    public List<PostDto> searchPosts(String query) {
        List<Post> posts = postRepository.searchPosts(query);
        return posts.stream().map(PostConverters::mapToPostDto).collect(Collectors.toList());
    }
```
# Add searchPosts method in PostRepository
```java
public interface PostRepository extends JpaRepository<Post, Long> {
    Optional<Post> findByUrl(String url);

    @Query("SELECT p FROM Post p WHERE " +
            "p.title LIKE CONCAT('%',:query,'%')" +
            "Or p.shortDescription LIKE CONCAT('%',:query,'%')")
    List<Post> searchPosts(String query);
}
```