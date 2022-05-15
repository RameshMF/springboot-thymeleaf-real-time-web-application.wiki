# Add Comment command to model in showPost handler method:
```
    @GetMapping("/post/{postUrl}")
    public String showPost(@PathVariable(value="postUrl") String postUrl,
                           Model model,
                           HttpServletRequest request,
                           HttpServletResponse response) throws IOException {
        PostDto postObj = postService.findPostByUrl(postUrl);
        // final PostsResponse postsResponse = postService.findPosts(10);
        //  model.addAttribute("postsResponse",postsResponse);
        model.addAttribute("post", postObj);

        CommentDto comment = new CommentDto();
        model.addAttribute("comment", comment);
        // model.addAttribute("comment",new Comment());

        // this.savePageView(request, postObj.get());
        return "blog/view_post";
    }
```
# Create create_comment Thymeleaf template
```
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:th="http://www.thymeleaf.org">
<head>
    <title>Spring Boot Thymeleaf Blog App</title>
</head>
<body>

    <div class="card">
        <div class="card-header">
            <h2>Leave a comment</h2>
        </div>
        <div class="card-body">
            <form class="form"
                  method="post"
                  th:action="@{/{postUrl}/comments(postUrl=${post.url})}"
                  th:object="${comment}">

                <div class="row">
                    <div class="mb-3 col-md-5">
                        <input class="form-control"
                               id="name"
                               name="name"
                               placeholder="Enter Name"
                               th:field="*{name}" type="text"
                        />
                    </div>
                </div>

                <div class="row">
                    <div class="mb-3 col-md-5">
                        <input class="form-control"
                               id="email"
                               name="email"
                               placeholder="Enter email"
                               th:field="*{email}"
                               type="email"
                        />
                    </div>
                </div>

                <div class="row">
                    <div class="mb-3 col-md-10">
						<textarea class="form-control"
                                  id="content"
                                  name="content"
                                  placeholder="Enter comment"
                                  rows="8"
                                  th:field="*{content}">
						</textarea>
                    </div>
                </div>

                <div class="row">
                    <div class="form-group col-md-5">
                        <button class="btn btn-primary" type="submit">Submit</button>
                    </div>
                </div>
            </form>
        </div>
</div>
</body>
</html>

```