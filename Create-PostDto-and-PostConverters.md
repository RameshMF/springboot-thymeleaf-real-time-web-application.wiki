# PostDto
```java
package net.javaguides.springboot.dto;

import lombok.Builder;
import lombok.Data;

import java.time.LocalDateTime;

@Data
@Builder    
public class PostDto {
    private Long id;
    private String title;
    private String url;
    private String content;
    private String shortDescription;
    private LocalDateTime createdOn;
    private LocalDateTime updatedOn;
    private Long viewCount;
}
```
# PostConverters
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