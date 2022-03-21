# PostRepository.java
```java
package net.javaguides.springboot.repositories;

import net.javaguides.springboot.entities.Post;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;

public interface PostRepository extends JpaRepository<Post, Long> {
    Optional<Post> findByUrl(String url);
}
```