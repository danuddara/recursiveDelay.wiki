Welcome to the recursiveDelay wiki!

```		<html>```
		```<head>```
		```<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>```
		```<script>```
		```$(function() {```



		  ```function setCookie(cname, cvalue, exdays) {```
			```var d = new Date();```
			```d.setTime(d.getTime() + (exdays * 24 * 60 * 60 * 1000));```
			```var expires = "expires=" + d.toGMTString();```
			```document.cookie = cname + "=" + cvalue + "; " + expires;```
		  ```}```

		  ```function getCookie(cname) {```
			```var name = cname + "=";```
			```var ca = document.cookie.split(';');```
			```for (var i = 0; i < ca.length; i++) {```
			  ```var c = ca[i];```
			  ```while (c.charAt(0) == ' ') c = c.substring(1);```
			  ```if (c.indexOf(name) == 0) {```
				```return c.substring(name.length, c.length);```
			  ```}```
			```}```
			```return "";```
		  ```}```
		  ```var x = 1000; //global variable timer ```
                     
		  ```function checkCookie() {/*handling the time delay with cookies*/```

			```var countdelay = getCookie("delay");```
		   
			```if (countdelay != "") {```
			  ```x = parseInt(countdelay);```
			  
			```} else {```

			  ```if (countdelay != "" && countdelay != null) {```
				```setCookie("delay", "" + x + "", 0.1);```
			  ```}```
			```}```
		  ```}```
                      ```function resetTimer()```
                      ```{```

                       ```console.log("reset");```
                     ```setTimeout( function() { x=1000; resetTimer(); }, 10000);```



                       ```}```

                       ```resetTimer();//reset the timer within time frames```
		  ```checkCookie();```
		  ```$(".btn").click(function() {```

			```$(".btn").not(this).css('color', '#ccc');```
			```$(".btn").not(this).attr('disabled', 'disabled');```
			```setTimeout(function() {```
			  ```$(".btn").not(this).removeAttr('disabled');```
			  ```$(".btn").not(this).css("color", "");```
			  ```forceMoredelay(); //increment more time after a click```
			```}, x);```

		  ```});```

		  ```function forceMoredelay() {```
			```if (x > 2000) { //delay reset at 2000```
			  ```x = 1000;```
			```}```
			```x += 150;```
			```console.log(x);```
			```setCookie("delay", x, 1);```

		  ```}```

		```});```
		```</script>```
		```</head>```
		```<body>```
		```<div><input type="button" value="download" class="btn" /></div>```
		```<div><input type="button" value="download" class="btn" /></div>```
		```<div><input type="button" value="download" class="btn" /></div>```
		```<div><input type="button" value="download" class="btn" /></div>```
		```<div><input type="button" value="download" class="btn" /></div>```
		```<div><input type="button" value="download" class="btn" /></div>```
		```</body>```
		```</html>```
