# vk

Exp 1:
const express = require("express");
const app = express();
const logger = (req, res, next) => {
 console.log("Method:", req.method, "URL:", req.url);
 next();
};
app.use("/college/students", logger);
app.get("/college/students", (req, res) => res.send("Student Home Page"));
app.get("/college/students/profile/view", (req, res) => res.send("Student Profile View Page"));
app.get("/college/students/profile/:id", (req, res) => res.send("Student Profile ID: " + req.params.id));
app.get("/college/marks/view", (req, res) => res.send("Student Marks View Page"));
app.get("/college/marks/:id", (req, res) => res.send("Marks of Student ID: " + req.params.id));

Exp 2:
const express = require("express");
const { body, validationResult } = require("express-validator");
const app = express();
app.use(express.json());
app.post("/user/register", [
 body("name").notEmpty().withMessage("Name is required"),
 body("email").isEmail().withMessage("Invalid email format"),
 body("age").isInt({ min: 18 }).withMessage("Age must be at least 18"),
], (req, res) => {
 const errors = validationResult(req);
 if (!errors.isEmpty()) return res.status(400).json({ errors: errors.array() });
 res.send("Validation Successful");
});
app.listen(3000);

Exp 3:
const express = require("express");
const mongoose = require("mongoose");
const app = express();
app.use(express.json());
mongoose.connect("mongodb://127.0.0.1:27017/studentDB");
const Student = mongoose.model("Student", new mongoose.Schema({
 name: String, usn: { type: String, unique: true }, branch: String, semester: Number
}));
app.post("/students", async (req, res) => res.status(201).json(await Student.create(req.body)));
app.get("/students", async (req, res) => res.json(await Student.find()));
app.listen(3000);

Exp 4:

const express = require("express");
const mongoose = require("mongoose");
const app = express();
app.use(express.json());
mongoose.connect("mongodb://127.0.0.1:27017/studentDB");
const Student = mongoose.model("Student", new mongoose.Schema({
 name: String, usn: { type: String, unique: true }, branch: String, semester: Number
}));
app.post("/students", async (req, res) => res.status(201).json(await Student.create(req.body)));
app.get("/students", async (req, res) => res.json(await Student.find()));
app.put("/students/:usn", async (req, res) =>
 res.json(await Student.findOneAndUpdate({ usn: req.params.usn }, req.body, { returnDocument: "after" })));
app.delete("/students/:usn", async (req, res) =>
 res.json(await Student.findOneAndDelete({ usn: req.params.usn })));

Exp 5:

const express = require("express");
const mongoose = require("mongoose");
const bcrypt = require("bcryptjs");
const app = express();
app.use(express.json());
mongoose.connect("mongodb://127.0.0.1:27017/authDB");
const User = mongoose.model("User", new mongoose.Schema({
 username: { type: String, unique: true },
 passwordHash: String
}));
app.post("/auth/register", async (req, res) => {
 const { username, password } = req.body;
 const passwordHash = await bcrypt.hash(password, 10);
 await User.create({ username, passwordHash });
 res.status(201).send("User registered successfully");
});
app.post("/auth/login", async (req, res) => {
 const { username, password } = req.body;
 const user = await User.findOne({ username });
 if (!user || !(await bcrypt.compare(password, user.passwordHash)))
 return res.status(401).send("Invalid username or password");
 res.send("Login successful");
});
app.listen(3000);