# Create a Delete button in Posts Page
```html
 <a th:onclick="'javascript:deletePost(\''+ ${post.id} +'\');'" class="btn btn-danger" >Delete</a>
```

# Create admin.js file under resources/static/js folder and add the following content
```javascript
function deletePost(postId)
{
	var confirmed = confirm('Are you sure to delete?');
	if(confirmed)
	{
		$.ajax({
		    url:   "/admin/posts/"+postId+"/delete",
		    method: 'delete',
		    success: function(){
		    	window.location = 'posts';
		    }
		});
	}
}
```
# Include admin.js in adminLayout.html
```
<script th:src="@{'/js/admin.js'}"></script>
```