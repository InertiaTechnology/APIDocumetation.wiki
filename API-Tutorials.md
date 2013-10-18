## Basic Test Request

The following example will show you how you can test your connection with the API. Sample uses a JavaScript request built using jQuery (see [here](http://jquery.com/) for info on jQuery.)

### 1. Authentication

First, insert your app's <code>appKey</code>.

<pre><code>var appKey = '[sample_api_key_here]';</code></pre>

Next, your <code>apiKey</code> or <code>accessToken</code> (the latter is obtained after a successful login request with <code>username</code> and <code>password</code>).

### 2. Prepare Code

<pre><code>function testConnection(){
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

## Login Function