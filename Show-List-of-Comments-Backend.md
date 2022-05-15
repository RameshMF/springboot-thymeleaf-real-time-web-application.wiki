# 1. Add comments object to PostDto
```java
private List<CommentDto> comments;
```
Complete code:
```
package net.javaguides.springboot.dto;

import jakarta.validation.constraints.NotEmpty;
import lombok.*;

import java.time.LocalDateTime;
import java.util.List;

@Setter
@Getter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class PostDto {
    private Long id;

    @NotEmpty
    private String title;
    private String url;

    @NotEmpty
    private String content;

    @NotEmpty
    private String shortDescription;
    private LocalDateTime createdOn;
    private LocalDateTime updatedOn;
    private Long viewCount;
    private List<CommentDto> comments;
}
```
# 2. Change CommentConverter to add comments to PostDto
```java
                .comments(
                        post.getComments()
                                .stream()
                                .map((comment) -> CommentConverter.mapToCommentDto(comment))
                                .collect(Collectors.toList())
                )
```
Complete code:
```
    public static PostDto mapToPostDto(Post post){

       return PostDto.builder()
                .id(post.getId())
                .title(post.getTitle())
                .content(post.getContent())
                .shortDescription(post.getShortDescription())
                .createdOn(post.getCreatedOn())
                .updatedOn(post.getUpdatedOn())
                .url(post.getUrl())
                .viewCount(post.getViewCount())
                .comments(
                        post.getComments()
                                .stream()
                                .map((comment) -> CommentConverter.mapToCommentDto(comment))
                                .collect(Collectors.toList())
                )
                .build();
    }
```