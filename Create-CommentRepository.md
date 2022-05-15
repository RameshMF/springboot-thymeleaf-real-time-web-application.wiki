# Create CommentRepository
```java
package net.javaguides.springboot.repositories;

import net.javaguides.springboot.entities.Comment;
import org.springframework.data.jpa.repository.JpaRepository;

public interface CommentRepository extends JpaRepository<Comment, Long> {
}
```