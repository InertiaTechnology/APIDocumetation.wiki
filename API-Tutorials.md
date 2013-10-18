## Basic Test Request

The following example will show you how you can test your connection with the API.

### 1. Authentication

First, 

<pre><code>
API_KEY = '[sample_api_key_here]';
REQUEST_URL = 'https://api.social-inertia.com/v4/test';
</code></pre>

<pre><code>
function testConnection(){
	$.ajax({
		url: 'https://api.social-inertia.com/v4/test',
		type: 'get',
		data: {'appKey': '[your_appKey_here]', 'apiKey':''},
		dataType: 'json',
		error: function() {alert('Could not connect to API!');},
		success: function(json) {
			if (json['message']){
				alert(json['message']);
			}else{
				alert('Could not connect to API!');
			}
		}
	});
}
</code></pre>