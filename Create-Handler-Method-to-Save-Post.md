# Create Handler Method to Save Post
When the user clicks on submit button on the form, an HTTP POST request will be sent to the relative URL //admin/posts, so we need to code the handler method in the controller class as follows:

```
    @PostMapping(value="/admin/posts")
    public String createPost(@ModelAttribute("post") PostDto post) {
        String url = getUrl(post.getTitle());
        post.setUrl(url);
        PostDto createdPost = this.postService.createPost(post);
        return "redirect:/admin/posts";
    }

    private static String getUrl(String postTitle)
    {
        String title = postTitle.trim().toLowerCase();
        String url = title.replaceAll("\\s+", "-");
        url = url.replaceAll("[^A-Za-z0-9]", "-");
        url = url.replaceAll("-+", "-");
        return url;
    }
```
handling form submission with Spring MVC is very simple and easy – just use the @ModelAttribute annotation – then it will read form data and set the values to fields of the model object. So in the method, we can print the user object. No need to write code to get form data.
