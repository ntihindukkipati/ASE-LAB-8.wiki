Welcome to the ASE-LAB-8 wiki!
ASE 
LAB -TUTORIAL 8
LOGIN PAGE:

 
In this, we have created a login page using the previous assignment bootstrap. This page takes the user name and password and upon clicking the login button it generates a token by a post method.

HOME PAGE:
 
Upon clicking the button get my token payload details it displays the details in app.js file details using the generated token.

 
In this way we are storing the token in local storage by name auth which is further used to retrieve the values in home page.
 
In the above picture we are showing how we have retrieved values form node file using the token auth using http.get method. Here we are retrieving the auth value from the local storage which we have stored while logging in.
  
In the upon logging-in we are doing a post method on the node server where we are retrieving the token and storing it in the local storage in terms of auth value.
 
I have used the same node file. We have just changed the data.
Contribution:
Dukkipati Sri Sai Nithin Chowdary (class id :05 ) code, documentation
Skoglund Rod (class id : 23) UI part
