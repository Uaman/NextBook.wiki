# **Frontend statistic**
For getting frontend data from your JSP page, include this js, using this order(example from profile.jsp):  
```javascript
<script src="//ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
<script src="https://d26b395fwzu5fz.cloudfront.net/3.2.6/keen.min.js"></script> 
<script src="<c:url value="../../../resources/js/statistic/common-web.js" />" type="text/javascript"></script> 
<script src="<c:url value="../../../resources/js/statistic/statistic.min.js" />" type="text/javascript">/script> 
```  
# **Backend statistic**

**These methods are created by one person, so if you see better architecture then tell about it, we should improve it. Methods can be added if they are necessary. In process of improving.**

For user activity tracking we use keen.io service and it's API.  [Keen.io](http://keen.io/)
You should register on this service and ask **vasya.kutsyk@gmail.com** to add you to PROJECT MEMBERS. After this you will be able to get statistic data and work with them using keen.io service.  

**Sending data to service.** To send data from your method to service use:   **StatisticUtil** class.  
This class have such methods:  
```java
   public static void DeleteEvent(User who, Object object);
   public static void RegistrationEvent(User newUser);
   public static void AddEvent(User who, Object object);
   public static void UploadEvent(User who, MultipartFile file);
   public static void UpdateEvent(User who, Object oldObject, Object newObject);
```
**Example:**  
```java
public @ResponseBody boolean addUser(@RequestBody RegisterUserForm form){
        User user = new User();
        user.setName(form.getName());
        user.setEmail(form.getEmail());
        user.setPassword(md5PasswordEncoder.encodePassword(form.getPassword(), null));
        user.setActive(true);
        Role role = new Role();
        role.setId(1);
        user.setRole(role);
        user = userProvider.update(user);
        **statisticUtil.RegistrationEvent(user);**  
        return user != null;
}
```
**This methods are created by one person, so if you see better architecture then tell about it, we should improve it. Methods can be added if they are necessary. In process of improving.**