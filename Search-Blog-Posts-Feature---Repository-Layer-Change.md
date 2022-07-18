# Change PostRepository for Search blog posts functionality
Let's create JPQL query to search blog posts based on post title or short description
```java
    @Query("SELECT p FROM Post p WHERE LOWER(p.title) like ?1 or LOWER(p.shortDescription) like ?1")
    List<Post> searchPosts(String query);
```
Complete code:
```
package net.javaguides.springboot.repositories;

import net.javaguides.springboot.entities.Post;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;

import java.util.List;
import java.util.Optional;

public interface PostRepository extends JpaRepository<Post, Long> {
    Optional<Post> findByUrl(String url);

    @Query("SELECT p FROM Post p WHERE LOWER(p.title) like ?1 or LOWER(p.shortDescription) like ?1")
    List<Post> searchPosts(String query);
}
```
