# 🚀 Руководство по размещению сайта

## Вариант 1: GitHub Pages (бесплатно)

### Шаги:
1. Создайте репозиторий на GitHub
2. Загрузите все файлы проекта
3. Перейдите в Settings → Pages
4. Выберите ветку `main` и корневую папку `/`
5. Сохраните настройки
6. Сайт будет доступен по адресу: `https://ваш-username.github.io/название-репозитория/`

**Время развертывания:** 2-5 минут

---

## Вариант 2: Netlify (бесплатно)

### Через веб-интерфейс:
1. Зайдите на [netlify.com](https://netlify.com)
2. Перетащите папку с проектом в окно браузера
3. Сайт автоматически развернется
4. Получите бесплатный поддомен: `https://случайное-имя.netlify.app`

### Через Netlify CLI:
```bash
npm install -g netlify-cli
cd /путь/к/проекту
netlify deploy --prod
```

**Время развертывания:** 1-2 минуты

---

## Вариант 3: Vercel (бесплатно)

### Через веб-интерфейс:
1. Зайдите на [vercel.com](https://vercel.com)
2. Нажмите "Import Project"
3. Загрузите репозиторий или папку
4. Сайт развернется автоматически

### Через Vercel CLI:
```bash
npm install -g vercel
cd /путь/к/проекту
vercel --prod
```

**Время развертывания:** 1-2 минуты

---

## Вариант 4: Cloudflare Pages (бесплатно)

1. Зайдите на [pages.cloudflare.com](https://pages.cloudflare.com)
2. Создайте новый проект
3. Подключите GitHub репозиторий или загрузите файлы
4. Настройки сборки не требуются (статический сайт)
5. Деплой!

**Время развертывания:** 2-3 минуты

---

## Вариант 5: Собственный хостинг

### Требования к хостингу:
- Поддержка статических сайтов
- HTTPS (желательно)
- Минимум 10 МБ места

### Через FTP:
1. Подключитесь к серверу через FTP-клиент (FileZilla, Cyberduck)
2. Загрузите все файлы в корневую папку (`public_html` или `www`)
3. Убедитесь, что `index.html` находится в корне
4. Сайт доступен по вашему домену

### Через панель управления хостингом:
1. Войдите в cPanel / ISPmanager / DirectAdmin
2. Найдите "Файловый менеджер"
3. Загрузите все файлы в `public_html`
4. Готово!

---

## Вариант 6: Бесплатные хостинги

### InfinityFree
- [infinityfree.net](https://infinityfree.net)
- Неограниченное место
- PHP, MySQL
- Реклама на бесплатном плане

### 000webhost
- [000webhost.com](https://000webhost.com)
- 300 МБ места
- Без рекламы
- PHP, MySQL

---

## 📋 Чек-лист перед деплоем

- [ ] Все пути к изображениям относительные
- [ ] Проверена работа на мобильных
- [ ] Все ссылки рабочие
- [ ] Калькулятор работает корректно
- [ ] Тема сохраняется в localStorage
- [ ] Проверено в разных браузерах
- [ ] Оптимизированы изображения

---

## 🌐 Собственный домен

### Для GitHub Pages:
1. Купите домен (Namecheap, Google Domains, REG.RU)
2. В настройках DNS добавьте CNAME запись:
   ```
   www.ваш-домен.ru -> ваш-username.github.io
   ```
3. В настройках GitHub Pages укажите custom domain

### Для Netlify/Vercel/Cloudflare:
1. В настройках проекта добавьте свой домен
2. Следуйте инструкциям по настройке DNS
3. SSL сертификат настроится автоматически

---

## 🔧 Рекомендуемая конфигурация

### Nginx:
```nginx
server {
    listen 80;
    server_name ваш-домен.ru;
    root /путь/к/проекту;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # Кэширование статики
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|webp)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

### Apache (.htaccess):
```apache
# Включить сжатие
<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/html text/css text/javascript application/javascript image/svg+xml
</IfModule>

# Кэширование
<IfModule mod_expires.c>
    ExpiresActive On
    ExpiresByType image/jpg "access plus 1 year"
    ExpiresByType image/jpeg "access plus 1 year"
    ExpiresByType image/png "access plus 1 year"
    ExpiresByType image/webp "access plus 1 year"
    ExpiresByType image/svg+xml "access plus 1 year"
    ExpiresByType text/css "access plus 1 month"
    ExpiresByType application/javascript "access plus 1 month"
</IfModule>
```

---

## 📊 Мониторинг после деплоя

### Google Analytics:
Добавьте перед закрывающим тегом `</head>`:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### Yandex Metrika:
```html
<!-- Yandex.Metrika counter -->
<script type="text/javascript" >
   (function(m,e,t,r,i,k,a){m[i]=m[i]||function(){(m[i].a=m[i].a||[]).push(arguments)};
   m[i].l=1*new Date();
   for (var j = 0; j < document.scripts.length; j++) {if (document.scripts[j].src === r) { return; }}
   k=e.createElement(t),a=e.getElementsByTagName(t)[0],k.async=1,k.src=r,a.parentNode.insertBefore(k,a)})
   (window, document, "script", "https://mc.yandex.ru/metrika/tag.js", "ym");

   ym(XXXXXX, "init", {
        clickmap:true,
        trackLinks:true,
        accurateTrackBounce:true
   });
</script>
```

---

## 🎯 Оптимизация после деплоя

1. **Сжатие изображений:**
   - Используйте TinyPNG / ImageOptim
   - Конвертируйте PNG → WebP где возможно

2. **Минификация:**
   - HTML: [html-minifier.com](https://www.html-minifier.com)
   - CSS: встроен в браузер или используйте cssnano
   - JS: используйте UglifyJS или Terser

3. **CDN (опционально):**
   - Cloudflare (бесплатно)
   - CloudFront (AWS)

---

## 📞 Помощь

Если возникли проблемы:
1. Проверьте консоль браузера (F12)
2. Убедитесь, что все файлы загружены
3. Проверьте пути к изображениям
4. Очистите кэш браузера (Ctrl+F5)

---

**Рекомендуемый вариант:** Netlify или Vercel для быстрого старта, GitHub Pages для долгосрочного использования.
