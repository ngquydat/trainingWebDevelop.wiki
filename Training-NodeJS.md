https://github.com/ngquydat/trainingWebDevelop/pull/2

### SIMPLE CHAT
- [x] First App - Hello world
- [x] Create user for each tab of browser
- [ ] Show connected users list
- [ ] Show channel list
- [ ] Create a channel
- [ ] Join one channel
- [ ] Delete a channel

For Advance
- [ ] A registration system with the possibility to chat in a one-to-one chatroom
- [ ] History of all the conversations
- [ ] Online/offline labels

### SUPER CHAT
- [x] init angularjs [e2ddd93](https://github.com/ngquydat/trainingWebDevelop/commit/e2ddd93)
- [x] create basic views [fce33d5](https://github.com/ngquydat/trainingWebDevelop/commit/fce33d5)
- [x] add setting mongodb [75da438](https://github.com/ngquydat/trainingWebDevelop/commit/75da438)
- [x] feature regist newUser [668190f](https://github.com/ngquydat/trainingWebDevelop/commit/668190f)
- [x] feature login [c58c4d4](https://github.com/ngquydat/trainingWebDevelop/commit/c58c4d4)
- [x] feature show userList [504339f](https://github.com/ngquydat/trainingWebDevelop/commit/504339f)
- [x] feature show friendList [2529533](https://github.com/ngquydat/trainingWebDevelop/commit/2529533)
- [x] feature group message [a6cd2e7](https://github.com/ngquydat/trainingWebDevelop/commit/a6cd2e7)
- [x] feature private message  [c213963](https://github.com/ngquydat/trainingWebDevelop/commit/c213963)
- [x] feature chatbox history  [1172b86](https://github.com/ngquydat/trainingWebDevelop/commit/1172b86)
- [ ] feature make friend
### SETTING MONGODB
```php
db = module.exports;
db.user=mongoose.model('User',new Schema({
    name:String,
    password: String,
    email:String,
    friends:[]
},{strict: false}));
// search
db.user.findOne({"username":"datnq","password":"abc"},function(err,doc){
    // do something
});
// insert
db.user.create(newUser, function(err,doc){
    // do something
});
// search advance
db.messages.find({$or:[{sender:user1,receiver:user2},{sender:user2,receiver:user1}]}).sort({date: 1}).exec(function(err,messages){
    // do something
});
```
### USAGE
1. install git bash ([on windows](https://git-scm.com/download/win))
mở git bash và thực hiện các bước tiếp theo bên dưới
2. clone code
```
$ cd /c/xampp/htdocs/
$ git clone https://github.com/ngquydat/trainingWebDevelop.git
$ cd trainingWebDevelop
$ git checkout trainingNodeJS
```
3. install nodejs and npm ([on windows](https://treehouse.github.io/installation-guides/windows/node-windows.html))
4. install mongodb ([on windows](https://www.mongodb.com/download-center/community))
5. run application
```
$ cd superchat
$ npm install
$ npm start
```
6. going to http://localhost:3000