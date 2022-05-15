# 1. Create CommentService interface
```java
package net.javaguides.springboot.services;

import net.javaguides.springboot.entities.Comment;

public interface CommentService {
    Comment createComment(Comment comment);
}
```
# 2. CommentServiceImpl class
```java
package net.javaguides.springboot.services.impl;

import net.javaguides.springboot.entities.Comment;
import net.javaguides.springboot.repositories.CommentRepository;
import net.javaguides.springboot.services.CommentService;
import org.springframework.stereotype.Service;

@Service
public class CommentServiceImpl implements CommentService {

    private CommentRepository commentRepository;

    public CommentServiceImpl(CommentRepository commentRepository) {
        this.commentRepository = commentRepository;
    }

    @Override
    public Comment createComment(Comment comment) {
        return commentRepository.save(comment);
    }
}
```