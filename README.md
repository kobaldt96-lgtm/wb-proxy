# wb-proxy

Простой HTTP-прокси сервер на Node.js.

## Установка

```bash
npm install
```

## Запуск

```bash
node index.js
```

## Использование

Сервер запускается на порту `8080` по умолчанию.

Пример запроса через прокси:

```bash
curl -x http://localhost:8080 https://example.com
```
