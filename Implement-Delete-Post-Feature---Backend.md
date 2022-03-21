
# Create Delete Handler Method Returns String/Json - Ajax call ( don't return view)
```
    @ResponseBody
    @DeleteMapping("/admin/posts/{postId}/delete")
    public String deletePost(@PathVariable("postId") Long postId)
    {
        postService.deletePost(postId);
        return "success";
    }

```
# Service layer changes
Add deletePost method in PostService and PostServiceImpl

## PostService change
```
package net.javaguides.springboot.services;

import net.javaguides.springboot.dto.PostDto;

import java.util.List;

public interface PostService {

    void deletePost(Long postId);
}
```

## PostServiceImpl change
```
    @Override
    public void deletePost(Long postId) {
        postRepository.deleteById(postId);
    }
```