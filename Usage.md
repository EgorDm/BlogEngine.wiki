### **Getting BlogEngine instance:**

Just use `$bea` variable to get a BEBlogAPI. You can call all the methods from this instance.

## **User management:**

**Registering a user:**
To register a user you must use this method.

`$bea->user->register($fullname, $email, $username, $password, $defaultgroup);`

**Logging in a user:**
To login a user you must use this method.

`$bea->user->login($username, $password);`

**Logging in check:**
To check if a user is logged in you can use this method.

`$isloggedin = $bea->user->is_logged_in();`
