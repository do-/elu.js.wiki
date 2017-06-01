Открывает заданный URL в текущем окне браузера и прерывает исполнение текущей функции.

==Пример==
<pre>
 function draw_page () {

    setup_request ()
    setup_user    ()
 
    if (!$_USER) return use.block ('logon')                  
    if (!$_REQUEST.type) redirect ('/users/')   

      // Если $_REQUEST.type не было, до этой строки исполнение уже не дойдёт

    require (['tmilk/buttons', 'tmilk/tables'], showIt)
 }
</pre>

==Побочное действие==

Выбрасывает в качестве исключения строку <code>'core.ok.redirect'</code>. Предполагается, что охватывающий обработчик, перехватив, что-либо, начинающееся с 'core.ok', должен продолжать работу, не сигнализируя об ошибках.