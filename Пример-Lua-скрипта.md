<h1>main.lua</h1>

`local banned_html = [[`<br>
&nbsp;`<html lang = "ru">`<br>
&nbsp;&nbsp;`<head>`<br>
&nbsp;&nbsp;&nbsp;`<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />`<br>
&nbsp;&nbsp;&nbsp;`<title>BANNED IP ADDRESS</title>`<br>
&nbsp;&nbsp;`</head>`<br>
&nbsp;&nbsp;`<body>`<br>
&nbsp;&nbsp;&nbsp;`<div align = "center">`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`<h1>Ваш IP Address был забанен</h1>`<br>
&nbsp;&nbsp;&nbsp;`</div>`<br>
&nbsp;&nbsp;`</body>`<br>
&nbsp;`</html>`<br>
`]]`<br><br>

`local notfound_html = [[`<br>
&nbsp;`<html lang = "ru">`<br>
&nbsp;&nbsp;`<head>`<br>
&nbsp;&nbsp;&nbsp;`<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />`<br>
&nbsp;&nbsp;&nbsp;`<title>404 - Не найдено</title>`<br>
&nbsp;&nbsp;`</head>`<br>
&nbsp;&nbsp;`<body>`<br>
&nbsp;&nbsp;&nbsp;`<div align = "center">`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`<h1>404 - Страница не найдена</h1>`<br>
&nbsp;&nbsp;&nbsp;`</div>`<br>
&nbsp;&nbsp;`</body>`<br>
&nbsp;`</html>`<br>
`]]`<br><br>

`function OnGetRequest(client,request,ipaddress)`<br>
&nbsp;`if ipaddress == "192.168.1.1" then`<br>
&nbsp;&nbsp;`SendHTMLCode(false,client,banned_html)`<br>
&nbsp;`else`<br>
&nbsp;&nbsp;`if request == "" or request == "index" then`<br>
&nbsp;&nbsp;&nbsp;`SendHTMLPage(false,client,"html\\index.html")`<br>
&nbsp;&nbsp;`elseif request == "downloadfile_step1" then`<br>
&nbsp;&nbsp;&nbsp;`SendHTMLPage(false,client,"html\\success_download.html")`<br>
&nbsp;&nbsp;`elseif request == "favicon.ico" then`<br>
&nbsp;&nbsp;&nbsp;`SendImage(client,"html\\data\\icon1.ico")`<br>
&nbsp;&nbsp;`elseif request == "image1" then`<br>
&nbsp;&nbsp;&nbsp;`SendImage(client,"html\\data\\bitmap1.bmp")`<br>
&nbsp;&nbsp;`elseif request == "image2" then`<br>
&nbsp;&nbsp;&nbsp;`SendImage(client,"html\\data\\image2.png")`<br>
&nbsp;&nbsp;`elseif request == "downloadfile_step2" then`<br>
&nbsp;&nbsp;&nbsp;`SendFile(client,"html\\data\\HexEditor.exe","HexEditor_v1.0.0.1.exe")`<br>
&nbsp;&nbsp;`else`<br>
&nbsp;&nbsp;&nbsp;`SendHTMLCode(false,client,notfound_html)`<br>
&nbsp;&nbsp;`end`<br>
&nbsp;`end`<br>
`end`<br><br>

`function OnPostRequest(client,request,thread,ipaddress)`<br>
&nbsp;`if request == "uploadfile" then`<br>
&nbsp;&nbsp;`-- SAVE FILE USING LUA from file html\data\temp\temp_%thread%.tmp`<br>
&nbsp;&nbsp;`SendHTMLPage(false,client,"html\\success_upload.html")`<br>
&nbsp;`elseif request == "imput1" then`<br>
&nbsp;&nbsp;`-- SEND HTML CODE USING LUA from file html\data\temp\temp_%thread%.tmp`<br>
&nbsp;`else`<br>
&nbsp;&nbsp;`SendHTMLPage(false,client,"html\\index.html")`<br>
&nbsp;`end`<br>
`end`<br>