```
#!text
Существует не исправленные моменты, такие как sendFrom вместо token. В ближайшее время будет исправлено.

Так же есть еще не переделанные ответы (не нормализованные)

```



# Connection #

```
#! js
var socket = io.connect('http://"server_address":3000');
```

#Registration#

For registration need to send event *"register"* which 4 parameters *{login, pass, firstName, lastName}* and in callback you get information *{ registration: {true - if all OK; false - if have error}, data(text result)/info(text error)}*

**Example:**

```
#!js

Socket.emit("register", {login, pass, firstName, lastName}, function(callback){
 if (callback .success==true) callback.data{token} ... //Your registration completed. 
 if (callback .success==false) callback.info ... //An error occurred while registering.
....
})
```

#Log in#

Для авторизации нужно отправить event "login" с параметрами (логин, пароль) в случае успешного прохождения авторизации в ответ, в callback, придет подписанная кука с именем пользователя.

```
#!js
socket.emit('login', { login: login, password: pass},
        function(callback) {
            nameCookie = callback.token;    //имеет вид user.6sdf4v57... (после точки - подпись)
            //... 
        });
}

```


#Session information#

При любом обновлении страницы (=>обновление сокета) нужно отправлять серверу свой токеy. В callback возвращается информация о друзях, ваш id, ...

**Example:**  

```
#!js

socket.emit('session information', {sendFrom: getUsername()}, (callback) => {
    //callback[i].login - логин юзера из списка друзей
    //callback[i].id - 
    }
    socket.emit('online', (callback) => {
        //Для моментальной проверки кто онлайн - вызываем сокет с событаем online. 
        //Смотрите подробнее в Friend list
    });
});

```


# Диалоги #

## Загрузка диалогов ##

Для загрузки существующих диалогов отправляем токен, в callback получаем массив диалогов со структурой id, name, где id - id диалога, name - название диалога

**Example:**  

```
#!js

socket.emit('loadRoom', getUsername(), function (callback) {
	/*Структура resopnce  = {success: truy/false, data: {idRoom, roomName}}	*/
    });

})
```

## Создание диалогов ##

Для создание нового диалога необходимо отправить сокет с событием addConversation и параметрами users - массив пользователей, которых нужно добавить в новый диалог; name — название диалога; sendFrom — токен, в callback вернется обновленный список диалогов, включая новый. При успешном создании получаем в callback такую структуру: {success:true, data {idRoom, nameRoom}}
При безуспешном создании диалога получаем success: false и такую структуру {success, info }
в info краткое описание проблемы. («Room is already created» / «Server-side error»)

**Example:**  

```
#!js

socket.emit('addConversation', {users: users, name: name, token: Your token}, function (callback) {
		/*Структура resopnce  = {success: truy/false, data: {idRoom, roomName}}	*/
    });

})

```

## Удаление диалогов ##

Для удаление существующего диалога, необходимо отправить сокет с событием  deleteConversation, в параметрах указать id диалога и свой токен, в callback вернется обновленный список диалогов, без удаленного. 	

* примечание: 
При удалении диалога выбранный диалог удалиться лишь у удаляемого, у других юзеров, находящихся в диалоге, данный диалог останется. * 

** Example: **  

```
#!js

socket.emit('deleteConversation', {room: id_room, token: myToken}, function (callback) {
	/* Структура responce: {success: true/false, rows: [{idRoom, nameRoom}], info}*/
    });

})

```


# Список друзей #

## Добавление в друзья ##

Чтобы добавить пользователя в друзья нужно отправить сокет с событием addFriends с параметрами user — логин добавляемого пользователя, token — ваш токен, 
 
**Example:**  

```
#!js

socket.emit('addFriend', {token: YourToken, friend}, (callback)=>{
	/* Структура callback: {success: true/false, data: {loginFriend}, info}*/
	

})

})

```

## Загрузка друзей ##

Чтобы загрузить список друзей нужно отправить сокет с событием Session information с параметрами token — ваш токен, в callback получите массив друзей. 

**Example:**  

*смотрите оглавление Session information*

## Онлайн друзья ##

Чтобы вывести друзей находящихся в сети, необходимо отправить сокет с событие online без параметров, в сокет с таким же событием (online) придет получите данные пользователя, находящегося онлайн. 

*примечание: 
 « socket.on('online'.. »  вызывается сервером каждый раз, когда друг появляется в онлайн, так же приходит не массив пользователей онлайн. Вызывается столько раз, сколько пользователей онлайн.* 

**Example:**  

```
#!js

socket.emit('online'); //говорим, что мы онлайн, и что хотим знать кто еще онлайн
//…
socket.on('online', (data) => {
    //data.id — id пользователя
    //data.UserName — логин пользователя
});
```

## Офлайн друзья ##

Чтобы отметить друга как offline необходимо написать сокет прослушивающий событие offline, на который, в случае дисконетка/выходы друга из сети, придет id и login последнего  

**Example:**
 
```
#!js

socket.on('offline', (data) => {
    //data.id — id пользователя
    //data.UserName — логин пользователя
});

```


# Сообщения #

## Отправка сообщения ##

Чтобы отправить сообщение необходимо отправить сокет с событием message и параметрами
idRoom — id диалога, messageText — сообщение, token — ваш токен. В callback, при успешной отправке, получаете success = true, data{}, либо success = false и кратку информацию по ошибке (info) 
 
*примечание:*
*Имеется поддержка определение и преобразование ссылки на .jpg и .png, в случае, если ссылка определилась, то в  data будет  data.attachment c параметрами  id (id сообщения), sendFrom (отправитель, в данном примере вы), imgpath (путь к изображению на сервере), date (дата время отправки смс).
При обычном смс  приходит data с параметрами id (id сообщения), sendFrom (отправитель, в данном примере вы), message (текст сообщения), date (дата время отправки смс). API поддерживает распознование ссылки среди текста, в таком случае в data буде 
и data.message, и  data.attachment.*

**Example:**  

```
#!js

socket.emit('message', {room, message, sendFrom}, function (callback) {
    // (callback .success) true - успешно отправлено, false - произошла ошибка
    //  (callback .data{id,message,from,idRoom,date, attacment{}}) 
    // (callback .data.attachment{id,from,imgPath,date})  ссылка распознана, есть данные для картинки
});
```