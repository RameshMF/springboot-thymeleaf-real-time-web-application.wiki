# Post.java
```java
package net.javaguides.springboot.entities;

import jakarta.persistence.*;
import lombok.Data;

import java.time.LocalDateTime;

@Data
@Entity
@Table(name = "posts")
public class Post {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "title", nullable = false, length = 150)
    private String title;

    private String url;

    @Lob
    @Column(nullable = false)
    private String content;
    private String shortDescription;
    private LocalDateTime createdOn = LocalDateTime.now();
    private LocalDateTime updatedOn;
    private Long viewCount = 0L;
}

```