There are three ways of POSTing content.

__Note__: Remember to replace _siteId_ and _contentId_ in the urls used below.

1.) HTML Form with File upload (multipart/form-data)
```html
	<form method="POST" action="http://localhost:52867/content/siteId/contentId" enctype="multipart/form-data">
		Select files to upload: <input type="file" name="content" />
		<br />
		<label for="author">Author</label>
		<input type="text" id="author" name="author" value="Arjan Einbu" />
		<br />
		<label for="label">Label</label>
		<input type="text" id="label" name="label" value="" />
		<br />
		<button>Click to upload</button>
	</form>
```

2.) HTML Form field upload (application/x-www-form-urlencoded)
```html
	<form method="POST" action="http://localhost:52867/content/siteId/contentId">
		Content to upload <textarea name="content" rows="6" cols="40"></textarea>
		<br />
		<label for="author">Author</label>
		<input type="text" id="author" name="author" value="Arjan Einbu" />
		<br />
		<label for="label">Label</label>
		<input type="text" id="label" name="label" value="" />
		<br />
		<label for="contentType">Content-Type</label>
		<input type="text" id="contentType" name="contentType" value="text/plain" />
		<br />
		<button>Click to upload</button>
	</form>
```
3.) Ajax upload (application/json)
```javascript
	// This sample uses jQuery
	var payload = {
		author: '...',
		label: '...',
		content: '...',
		contentType: 'text/plain'
	}

	$.ajax({
		url: 'http://localhost:52867/content/siteId/contentId',
		type: 'post',
		data: JSON.stringify(payload),
		dataType: 'json',
		contentType: 'application/json'
	}).then(function (data) {
		console.log(data);
		alert("Done!");
	}, function (err) {
		console.log(err);
		alert("Failed!");
	});
```