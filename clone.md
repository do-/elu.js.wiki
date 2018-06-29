Создание полной копии js-объекта.

Имеет смысл при использовании глобальных переменных: в частности, созданных посредством jQuery.data ()

<pre>
    var house = clone ($('body').data ('data').item)
    
    if (!house.usedyear) house.usedyear = 1600
</pre>