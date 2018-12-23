<h1>Функции</h1><br>

* функция для отправки клиенту HTML кода<br>
`SendHTMLCode(keep-alive?,client,code)`<br>

* функция для отправки клиенту HTML страницы<br>
`SendHTMLPage(keep-alive?,client,path)`<br>

* функция для отправки клиенту картинки<br>
`SendImage(client,path)`<br>

* функция для отправки файла клиенту с параметром Content-type: X/Y<br>
`SendData(client,path,type)`<br>

* функция для отправки клиенту файла<br>
`SendFile(client,path,name)`<br>

* функция которая закрывает соединение с клиентом в случае если соединение Keep-Alive<br>
`CloseConnection(client)`<br>

<h1>Функции обратного вызова</h1><br>

* обработчик GET запросов<br>
`OnGetRequest(client,request,ipaddress)`<br>

* обработчик POST запросов<br>
`OnPostRequest(client,request,thread,ipaddress)`<br>