# ASE 
## LAB -TUTORIAL 8
**LOGIN PAGE:**
![LOGIN](https://user-images.githubusercontent.com/54405951/67153076-e7450b00-f2a8-11e9-89e2-208ee3a20ec6.png)
 
In this, we have created a login page using the previous assignment bootstrap. This page takes the user name and password and upon clicking the login button it generates a token by a post method.

**HOME PAGE:**
 ![Home ts file](https://user-images.githubusercontent.com/54405951/67153078-e7dda180-f2a8-11e9-91c3-30824568f789.png)
Upon clicking the button get my token payload details it displays the details in app.js file details using the generated token.

 ![Login ts file](https://user-images.githubusercontent.com/54405951/67153075-e7450b00-f2a8-11e9-878a-2522bc847ab5.png)
In this way we are storing the token in local storage by name auth which is further used to retrieve the values in home page.
 ![Home ts file](https://user-images.githubusercontent.com/54405951/67153078-e7dda180-f2a8-11e9-91c3-30824568f789.png)
In the above picture we are showing how we have retrieved values form node file using the token auth using http.get method. Here we are retrieving the auth value from the local storage which we have stored while logging in.
  ![local storage](https://user-images.githubusercontent.com/54405951/67153080-e7dda180-f2a8-11e9-9bc6-4f047bbb803d.jpg)
In the upon logging-in we are doing a post method on the node server where we are retrieving the token and storing it in the local storage in terms of auth value.
 ![Node js file](https://user-images.githubusercontent.com/54405951/67153077-e7dda180-f2a8-11e9-8654-2dfa07f8fdc2.png) <br>
I have used the same node file. We have just changed the data.<br>
Contribution:<br>
Dukkipati Sri Sai Nithin Chowdary (class id :05 ) code, documentation<br>
Skoglund Rod (class id : 23) UI part
