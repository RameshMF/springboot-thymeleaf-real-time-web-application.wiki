# Add searchPosts in BlogController

Inject PostService before writing below handler method:
```
    @GetMapping("/search")
    public String searchPosts(@RequestParam(value="query", defaultValue="") String query,
                              Model model) {
        List<PostDto> postsResponse = postService.searchPosts(query);
        model.addAttribute("postsResponse",postsResponse);
        return viewsDir+"post_search_results";
    }
```


