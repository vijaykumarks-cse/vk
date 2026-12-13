9.  
const express = require("express"), mongoose = require("mongoose"); 
const passport = require("passport"), Local = require("passport
local").Strategy; 
const app = express(); 
app.use(express.json(), express.urlencoded({ extended: false }), 
passport.initialize()); 
mongoose.connect("mongodb://127.0.0.1:27017/FSD"); 
const User = mongoose.model("User", new mongoose.Schema({ user: String, 
password: String })); 
passport.use(new Local({ usernameField: "user" }, async (user, pass, 
done) => { 
try { let u = await User.findOne({ user, password: pass }); done(null, u 
|| false); } 
catch (err) { done(err); } 
})); 
app.post("/register", async (req, res) => { 
try { await User.create(req.body); res.send("Registered"); } 
catch (err) { res.status(400).send("Registration Failed"); } 
}); 
app.post("/login", passport.authenticate("local", { session: false }), 
(req, res) => res.send("Login Successful")); 
app.get("/", (req, res) => res.send("Passport Login App")); 
app.get("/profile", (req, res) => res.send("User Profile")); 
app.post("/logout", (req, res) => res.send("Logout Successful")); 
app.listen(4000, () => console.log("Server running at 
http://localhost:4000"));

1. Post : Register: http://localhost:4000/register  
2. Post: http://localhost:4000/login  
3. Get: http://localhost:4000/  
4. Get :Profile: http://localhost:4000/profile  
5. post: http://localhost:4000/logout

 
10.   
const express = require("express"), mongoose = require("mongoose"); 
const app = express(); app.use(express.json());  
mongoose.connect("mongodb://127.0.0.1:27017/FSD");  
const User = mongoose.model("User", new mongoose.Schema({ user: String, 
role: String }));  
app.post("/register", async (req, res) => { 
await User.create(req.body); res.send("User 
Saved");  
}); const checkRole = role => async (req, res, next) => { 
let u = await User.findOne({ user: req.params.user, role }); 
u ? next() : res.send("Access Denied");  
};  
app.get("/admin/:user", checkRole("admin"), (req, res) => 
res.send("Welcome Admin"));  
app.get("/user/:user", checkRole("user"), (req, res) => res.send("Welcome 
User"));  
app.listen(4000, () => console.log("Server running at 
http://localhost:4000"));

 
1. Register Admin  -
 POST  - URL: http://localhost:4000/register 
{  
"user": "admin1",  
"role": "admin"  
}  
Output: User Saved  
3. Access Admin  - Method:
4.  GET  - URL: http://localhost:4000/admin/admin1
 - Output: Welcome Admin  
5. Register User
    POST  - URL: http://localhost:4000/register   
{  
"user": "student1",  
"role": "user"  
}  
Output: User Saved
6. Access User
GET  - URL: http://localhost:4000/user/student1
Output: Welcome User  
7. Check Access Denied
GET  - URL: http://localhost:4000/admin/student1
 - Output: Access Denied


11.  not need of mongoDB 
const express = require("express"), session = require("express-session"); 
const app = express(); app.use(express.json(),  
session({secret:"vvce",resave:false,saveUninitialized:false})); 
const user = {username:"rohith",password:"rohith@123"}; 
app.post("/login",(req,res)=>{  
if(req.body.username==user.username && req.body.password==user.password){ 
req.session.user=user.username;req.session.visits=0; return 
res.send("Logged In");  
}  
res.send("Invalid Login");  
});  
app.get("/dashboard",(req,res)=>res.send(req.session.user?"Welcome  
"+req.session.user:"Please Login")); 
app.get("/profile",(req,res)=>{  
if(!req.session.user)return res.send("Please Login"); 
req.session.visits++;res.send("User: "+req.session.user+", Visits:  
"+req.session.visits);  
});  
app.post("/logout",(req,res)=>req.session.destroy(()=>res.send("Logged 
Out")));  
app.listen(3000,()=>console.log("Server running on port 3000"));

1. Login  - POST  - http://localhost:3000/login  
JSON:{"username":"rohith","password":"rohith@123"}  
2. Access Dashboard  - GET  - http://localhost:3000/dashboard  
3. Access Profile  - GET  - http://localhost:3000/profile  
4. Track Visits (Send Same Request Again)  - GET  - http://localhost:3000/profile  
5. Logout  - POST  - http://localhost:3000/logout  
6. Access Dashboard After Logout - 
GET  - http://localhost:3000/dashboard   
 
 
 
  
12. 
 
 const express = require("express"), mongoose = require("mongoose"); 
const jwt = require("jsonwebtoken"), app = express(); const secret 
= "vvce"; app.use(express.json());  
mongoose.connect("mongodb://127.0.0.1:27017/FSD"); const User = 
mongoose.model("User", new mongoose.Schema({ username: String, 
password: String })); app.post("/register", async (req, res) => {  
await User.create(req.body);  res.send("Registered");  
}); app.post("/login", async (req, res) => 
{  let u = await User.findOne(req.body);  
if (!u) return res.send("Invalid Login");  
 res.json({ token: jwt.sign({ username: u.username }, secret) });  
});  
app.get("/profile", (req, res) => {  
try {  
 let t = req.headers.authorization.split(" ")[1];  
 res.send("Access granted to protected profile: " + jwt.verify(t, 
secret).username);  
 } catch { res.send("Invalid Token"); }  
});  
app.listen(3000, () => console.log("Server running"));  
  
  
 1.POST  
 http://localhost:3000/register  
  
{"username":"vijay","password":"vijay6789"}  
  
  
2. Login API  
POST http://localhost:3000/login  
{"token":"YOUR_GENERATED_TOKEN"}  
  
  
3. Access Protected Profile
4. - GET http://localhost:3000/profile
- Authorization → Bearer Token  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
