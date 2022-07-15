# PostConverters
We have entity and dto classes in place. Now, let's write a Mapper to convert entity to DTO and vice versa.
```java
package net.javaguides.springboot.mappers;

import net.javaguides.springboot.dto.PostDto;
import net.javaguides.springboot.entities.Post;

public class PostConverters {

    public PostDto mapToPostDto(Post post){

       return PostDto.builder()
                .id(post.getId())
                .title(post.getTitle())
                .content(post.getContent())
                .shortDescription(post.getShortDescription())
                .createdOn(post.getCreatedOn())
                .updatedOn(post.getUpdatedOn())
                .url(post.getUrl())
                .viewCount(post.getViewCount())
                .build();
    }

    public Post mapToPost(PostDto postDto){

        return Post.builder()
                .id(postDto.getId())
                .title(postDto.getTitle())
                .content(postDto.getContent())
                .shortDescription(postDto.getShortDescription())
                .createdOn(postDto.getCreatedOn())
                .updatedOn(postDto.getUpdatedOn())
                .url(postDto.getUrl())
                .viewCount(postDto.getViewCount())
                .build();
    }
}
```