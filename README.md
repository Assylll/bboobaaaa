# Boba POS - Полнофункциональная система управления точкой продаж

**Electron + Next.js 14 + PostgreSQL + Prisma ORM**

Это готовое desktop приложение для управления кафе/барами с полной поддержкой POS операций, управления складом, аналитики и печати.

## 🎯 Основные возможности

### 📦 Управление кассой
- Быстрое создание заказов с интерфейсом POS
- Поддержка множественных способов оплаты
- Система скидок и акций
- История заказов и повторение заказов

### 📊 Аналитика и отчеты
- Графики продаж в реальном времени
- Анализ популярности товаров
- Статистика по способам оплаты
- Экспорт отчетов

### 🏪 Управление складом
- Отслеживание остатков товаров
- Оповещение о низких остатках
- История поступлений и перемещений
- Автоматический расчет переоценки

### 👥 Управление пользователями
- Система ролей (Администратор, Менеджер, Кассир, Склад)
- Логирование действий сотрудников
- Контроль доступа по функциям

### 🖨️ Печать
- Печать чеков на термопринтер
- Этикетки для кухни
- Форматирование чеков

### 💰 Финансы
- Управление счетами (наличная касса, карты и т.д.)
- Ведение смен с открытием/закрытием
- Контроль кассовых разрывов
- История всех транзакций

## 🚀 Быстрый старт

### Требования
- Node.js 18+
- PostgreSQL 14+
- npm или yarn

### Установка

1. **Клонируйте репо и установите зависимости:**
```bash
cd boba-pos
npm install
```

2. **Настройте базу данных:**
```bash
# Скопируйте .env.example в .env и отредактируйте
cp .env.example .env

# Отредактируйте DATABASE_URL для вашей PostgreSQL
# Пример: postgresql://user:password@localhost:5432/boba_pos
nano .env
```

3. **Создайте БД и таблицы:**
```bash
npm run db:generate
npm run db:push
```

4. **Запустите в режиме разработки:**
```bash
npm run dev
```

Приложение откроется на `http://localhost:3000` в Electron окне.

## 📂 Структура проекта

```
boba-pos/
├── public/
│   ├── electron.js          # Electron главный процесс
│   └── preload.js           # Preload скрипт для безопасности
├── prisma/
│   └── schema.prisma        # Схема БД
├── src/
│   ├── app/
│   │   ├── page.tsx                 # POS касса
│   │   ├── inventory/page.tsx       # Управление складом
│   │   ├── analytics/page.tsx       # Аналитика и отчеты
│   │   ├── users/page.tsx           # Управление пользователями
│   │   ├── api/
│   │   │   ├── orders/route.ts
│   │   │   ├── inventory/route.ts
│   │   │   ├── analytics/route.ts
│   │   │   ├── print/route.ts
│   │   │   └── ...
│   │   └── admin/                   # Админ панель
│   ├── components/
│   │   ├── NavShell.tsx             # Боковая навигация
│   │   ├── pos/
│   │   │   ├── Cart.tsx
│   │   │   ├── ProductCard.tsx
│   │   │   └── CustomizeModal.tsx
│   │   └── ui/
│   ├── lib/
│   │   ├── store.tsx                # Client store (React Context)
│   │   ├── utils.ts
│   │   └── ...
│   ├── server/
│   │   └── auth.ts
│   ├── types/
│   │   └── index.ts
│   └── data/
│       └── products.ts
├── package.json
└── tsconfig.json
```

## 🔑 Переменные окружения

```env
# БД
DATABASE_URL="postgresql://user:password@localhost:5432/boba_pos"

# Приложение
NODE_ENV=development
SESSION_SECRET=change_me_long_random_secret_here

# Админ по умолчанию (для первого входа)
ADMIN_USERNAME=admin
ADMIN_PASSWORD=admin123
```

## 📱 Использование

### Касса (`/`)
- Выберите товары из каталога
- Используйте поиск для быстрого поиска
- Настройте размер и доп. параметры
- Добавьте в корзину
- Завершите заказ (наличные/карта)

### Управление складом (`/inventory`)
- Просмотр текущих остатков
- Фильтрация по низким остаткам
- Ручное увеличение/снижение количества
- Оповещения об отсутствии товара

### Аналитика (`/analytics`)
- Графики продаж за период
- Топ товаров
- Статистика по способам оплаты
- Экспорт данных

### Пользователи (`/users`)
- Создание новых пользователей
- Назначение ролей
- Контроль активности

## 🛠️ Команды для разработки

```bash
# Разработка (Electron + Next.js dev server)
npm run dev

# Только Next.js dev server
npm run dev:next

# Только Electron
npm run dev:electron

# Сборка для production
npm run build

# Prisma миграции
npm run db:generate    # Генерация клиента
npm run db:push        # Синхронизация схемы с БД
npm run db:migrate     # Создание миграции
npm run db:studio      # Prisma Studio UI

# Проверка кода
npm run lint
```

## 🗄️ Модель данных

### Основные таблицы

**Users** - Сотрудники системы
- id, username, password, name, email
- role (ADMIN, MANAGER, CASHIER, WAREHOUSE)
- active, createdAt, updatedAt

**Products** - Каталог товаров
- id, name, nameRu, category, price
- description, emoji, available
- sizes (JSON)

**Inventory** - Остатки на складе
- id, productId, quantity
- minLevel, maxLevel, lastRestockDate

**Orders** - Заказы
- id, orderNumber, cashierId
- totalAmount, paymentMethod, status
- items (OrderItem[])

**Accounts** - Счета/способы расчета
- id, name, kind (CASH_REGISTER, CARD, etc)
- orderCount, totalTurnover

**Shifts** - Смены работы кассира
- id, shiftNumber, cashierId
- openingCash, closingCash, difference
- status (OPEN, CLOSED)

**AuditLog** - Логирование действий
- id, userId, action, entity, entityId
- oldValue, newValue, timestamp

**Analytics** - Аналитика (за день)
- id, date, totalSales, ordersCount
- averageOrderValue, topProduct, topCategory
- paymentBreakdown (JSON)

## 🔐 Безопасность

- Cookie-based сессии с httpOnly флагом
- Хеширование паролей (bcryptjs)
- Context Isolation в Electron
- Preload скрипт для безопасного IPC
- Валидация данных на backend
- CORS защита

## 📦 Сборка для production

```bash
# Полная сборка (Next.js + Electron)
npm run build

# Результаты:
# - .next/standalone/   - Next.js продакшн код
# - dist/              - Electron приложение
```

## 🐛 Решение проблем

### PostgreSQL не подключается
```bash
# Проверьте переменную DATABASE_URL в .env
# Убедитесь, что PostgreSQL запущен и БД создана
psql -c "CREATE DATABASE boba_pos;"
```

### Electron не запускается
```bash
# Проверьте что Next.js dev server запущен на localhost:3000
# Очистите кэш Electron
rm -rf ~/Library/Application\ Support/Electron/
```

### Миграции не применяются
```bash
npm run db:generate
npm run db:push
```

## 📄 Лицензия

MIT

## 📞 Поддержка

Для вопросов и проблем создавайте issues в репозитории.
BOBA_POS_SESSION_SECRET=change_me_long_random_secret
```

Если не задать, используются значения по умолчанию.

## Важно про хранилище

Поддерживаются 2 режима:

- `STATE_STORAGE=redis` + `UPSTASH_REDIS_REST_URL` + `UPSTASH_REDIS_REST_TOKEN` -> постоянная БД (рекомендуется для Vercel).
- Можно использовать эквивалентные переменные Vercel: `KV_REST_API_URL` + `KV_REST_API_TOKEN`.
- `STATE_STORAGE=file` -> файловая БД `STATE_DATA_DIR/state.json` (удобно локально).
- Если задан `STATE_STORAGE=redis`, но Redis env отсутствуют/недоступны, приложение автоматически переключится на файловое хранилище и запишет предупреждение в лог.

Если `STATE_STORAGE` не задан, приложение автоматически выбирает Redis при наличии `UPSTASH_*`, иначе файл.

## Деплой на Vercel (легко и постоянно)

1. Запушить проект в GitHub/GitLab/Bitbucket.
2. Импортировать репозиторий в Vercel (Next.js определяется автоматически).
3. Подключить Upstash Redis в проект:
   - через Dashboard: `Integrations -> Browse Marketplace -> Upstash`
   - или CLI: `vercel integration add upstash`
4. В `Project Settings -> Environment Variables` добавить:
   - `STATE_STORAGE=redis`
   - `ADMIN_USERNAME`
   - `ADMIN_PASSWORD`
   - `BOBA_POS_SESSION_SECRET`
   - `UPSTASH_REDIS_REST_URL` и `UPSTASH_REDIS_REST_TOKEN` (или `KV_REST_API_URL` и `KV_REST_API_TOKEN`)
5. Запустить deploy.
6. Если изменили env-переменные, сделать redeploy.

Пример минимального `.env`:

```env
STATE_STORAGE=redis
UPSTASH_REDIS_REST_URL=https://...upstash.io
UPSTASH_REDIS_REST_TOKEN=...
ADMIN_USERNAME=admin
ADMIN_PASSWORD=change_me
BOBA_POS_SESSION_SECRET=long_random_secret
```

## Чековый принтер (QZ Tray)

В кассе добавлены:

- `Тест-чек`
- `Последний чек`
- `Автопечать` после успешной оплаты

Как подключить:

1. Установить драйвер принтера в ОС и проверить печать тестовой страницы.
2. Установить и запустить QZ Tray на кассовом ПК.
3. В кассе указать имя принтера (или оставить пусто для принтера по умолчанию).
4. Нажать `Тест-чек`.
# bboobaaaa
# bboobaaaa
# wert-
# wert-
