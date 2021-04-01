# How to install step by step modharbour

<br>Copy the dll files from the bin folder to the apache\bin folder
<br>Copy \harbour\mod_harbour.so to apache\modules\mod_harbour.so
<br>Copy \harbour\libharbour.dll to apache\htdocs\libharbour.dll

Edit apache\conf\httpd.conf and write this lines

>LoadModule harbour_module modules/mod_harbour.so
><br>SetEnv LIBHARBOUR "<dir_apache>\htdocs\libharbour.dll"

><FilesMatch "\.(prg|hrb)$">
><br>&nbsp;&nbsp;&nbsp;&nbsp;SetHandler harbour
><br>\<\/FilesMatch>



Restart server !


Now, you can create this file for test: htdocs\hello.prg 

>function main()
  ><br>&nbsp;&nbsp;&nbsp;&nbsp;? 'Hello friend! The time is ' + time() 
><br>return nil

Write in your browse navigator: localhost/hello,prg


Enjoy it ! :-) 






