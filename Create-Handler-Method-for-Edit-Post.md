# 1. Add Edit Button in Posts Page
```
<a th:href="@{/admin/posts/{postId}/edit(postId=${post.id})}" class="btn btn-primary">Edit</a>
```
# 2. Create Handler Methof for Edit Post Page
```java
    @GetMapping("/admin/posts/{postId}/edit")
    public String editPostForm(@PathVariable("postId") Long postId,
                               HttpServletResponse response,
                               Model model) throws IOException {
        PostDto post = postService.findPostById(postId);
        model.addAttribute("post", post);
        return "admin/editpost";
    }
```
# 3. Change Service Layer for findPostById method
## PostService change
```
public interface PostService {
    List<PostDto> findAllPosts();

    PostDto createPost(PostDto post);

    PostDto findPostById(Long postId);
}
```
## PostServiceImpl change
```java
    @Override
    public PostDto findPostById(Long postId) {
        return PostConverters.mapToPostDto(postRepository.findById(postId).get());
    }
```