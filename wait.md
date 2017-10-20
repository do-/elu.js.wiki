Асинхронный аналог цикла <code>while</code>, реализованный на основе [https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/setInterval setInterval()].

Получив на вход объект <code>o</code>, данная функция начинает каждые <code>o.interval</code> мс (по умолчанию 100) вызывать <code>o.until()<code>. Когда она возвращает истинное значение, итерации прекращаются и происходит вызов <code>o.then()<code> (если таковая определена).

Примеры использования см. [[jerk]] и [[staticURL]].