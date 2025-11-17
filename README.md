### В терминале запусти docker-compose up --build это создаст контейнер и в процессе билда выполнит npm init -y.
Файл package.json появится рядом с Dockerfile - он будет автоматически вытянут благодаря volume монтажу (.:/app)

### Как запустить в фоновом режиме:
docker-compose up -d

### Как остановить и удалить контейнер:
docker-compose down

### Чтобы контейнер автоматически не завершался:
В файл docker-compose.yaml в commands допиши "&& tail -f /dev/null" (без кавычек)

### Чтобы в контейнер установить Webpack:
В файл docker-compose.yaml в commands допиши "&& npm i -D webpack@5.69.1 webpack-cli@4.9.2" (без кавычек), добавится дополнительный файл package-lock.json

### Чтобы в контейнер установить Vite:
В файл docker-compose.yaml в commands допиши "&& npm i -D vite@latest" (без кавычек), добавится дополнительный файл package-lock.json
Для работы нужно установить дополнительный плагин  "npm i -D @vitejs/plugin-react" или "npm i -D @vitejs/plugin-vue"
