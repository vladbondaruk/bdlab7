# Звіт з лабораторної роботи №7

## Загальна інформація

- **ПІБ студента:** Бондарук Владислав Анатолійович
- **Група:** ІПЗ-31
- **Тема:** Блог-система на MongoDB з вебінтерфейсом
- **Рівень виконання:** 1 (самооцінка: 3, «задовільно»)
- **Репозиторій:** https://github.com/vladbondaruk/bdlab7

## Середовище

- MongoDB 8.0 у контейнері Podman (Fedora), база даних `blog_system`;
- `mongosh` для виконання скриптів (запускаються командою `podman exec mongo mongosh --quiet /blog_scripts/<файл>.js`);
- Node.js, Express і драйвер `mongodb` для вебсервера;
- HTML + JavaScript для клієнтського інтерфейсу.

## 1. Проєктування схеми документів

Схему спроєктовано під основні сценарії блогу: відображення списку постів із автором і категорією та відкриття одного поста разом із коментарями. Тому застосовано гібридну модель.

- **Коментарі вбудовані в пост** (зв'язок «один до кількох»): вони завжди читаються разом із постом, а їх кількість обмежена, тож для відображення поста не потрібен додатковий запит чи `$lookup`.
- **Автор і категорія вбудовані частково** (`user_id`/`category_id` плюс `username`, `avatar_url`, `name`): для картки поста вистачає одного документа, а повні дані залишаються в колекціях `users` і `categories` за посиланням.
- **Лічильники** (`statistics.views`, `likes`, `comments_count`, `posts_count`) зберігаються в документах (патерн Computed), щоб не рахувати їх щоразу агрегацією.
- **Теги** зберігаються масивом рядків у пості.

Недолік такого підходу: частину даних продубльовано (наприклад, `username` у постах і коментарях), тому при зміні імені користувача потрібно оновлювати вбудовані копії.

### Колекція `users`

| Поле | Тип | Обмеження |
|------|-----|-----------|
| `_id` | ObjectId | первинний ключ |
| `username` | string | 3-30 символів, унікальне |
| `email` | string | формат email, унікальне |
| `password_hash` | string | не менше 60 символів (bcrypt) |
| `role` | string | `admin`, `author`, `reader` |
| `profile` | object | `full_name`, `bio`, `avatar_url`, `website` |
| `statistics` | object | `posts_count`, `comments_count` |
| `created_at`, `last_login` | date | `created_at` обов'язкове |
| `status` | string | `active`, `suspended`, `deleted` |

### Колекція `posts`

| Поле | Тип | Обмеження |
|------|-----|-----------|
| `_id` | ObjectId | первинний ключ |
| `title` | string | 3-200 символів |
| `slug` | string | унікальний, `^[a-z0-9-]+$` |
| `content` | string | не менше 100 символів |
| `excerpt` | string | короткий опис |
| `author` | object | `user_id` (ObjectId), `username`, `avatar_url` |
| `category` | object | `category_id` (ObjectId), `name` |
| `tags` | array of string | теги |
| `featured_image` | string | URL зображення |
| `status` | string | `draft`, `published`, `archived` |
| `comments` | array of object | `comment_id`, `author`, `text`, `created_at`, `status`, `likes` |
| `statistics` | object | `views`, `likes`, `comments_count` |
| `created_at`, `updated_at`, `published_at` | date | `created_at` обов'язкове |

### Колекція `categories`

| Поле | Тип | Обмеження |
|------|-----|-----------|
| `_id` | ObjectId | первинний ключ |
| `name` | string | 2-50 символів, унікальна |
| `slug` | string | унікальний, `^[a-z0-9-]+$` |
| `description` | string | опис |
| `statistics.posts_count` | number | кількість постів |
| `created_at` | date | обов'язкове |

## 2. Колекції з валідацією схеми

Колекції створено командою `createCollection` з валідатором `$jsonSchema` (скрипт `01_create_collections.js`). Для кожної колекції задано обов'язкові поля, типи, діапазони довжин, шаблони (`pattern`) і перелічення (`enum`).

```javascript
const d = db.getSiblingDB('blog_system');
['users', 'posts', 'categories'].forEach(function (c) { d.getCollection(c).drop(); });

d.createCollection('users', {
  validator: {
    $jsonSchema: {
      bsonType: 'object',
      required: ['username', 'email', 'password_hash', 'role', 'created_at'],
      properties: {
        username: { bsonType: 'string', minLength: 3, maxLength: 30,
          description: "Ім'я користувача має бути рядком від 3 до 30 символів" },
        email: { bsonType: 'string', pattern: '^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$',
          description: 'Email має відповідати стандартному формату' },
        password_hash: { bsonType: 'string', minLength: 60, description: "Хеш пароля обов'язковий" },
        role: { enum: ['admin', 'author', 'reader'], description: 'Роль: admin, author або reader' },
        status: { enum: ['active', 'suspended', 'deleted'], description: 'Статус користувача' },
        created_at: { bsonType: 'date', description: "Дата створення обов'язкова" }
      }
    }
  }
});

d.createCollection('posts', {
  validator: {
    $jsonSchema: {
      bsonType: 'object',
      required: ['title', 'content', 'author', 'created_at', 'status'],
      properties: {
        title: { bsonType: 'string', minLength: 3, maxLength: 200,
          description: 'Назва має бути від 3 до 200 символів' },
        slug: { bsonType: 'string', pattern: '^[a-z0-9-]+$',
          description: 'Slug має містити лише малі літери, цифри та дефіси' },
        content: { bsonType: 'string', minLength: 100, description: 'Контент має містити мінімум 100 символів' },
        author: {
          bsonType: 'object',
          required: ['user_id', 'username'],
          properties: { user_id: { bsonType: 'objectId' }, username: { bsonType: 'string' } }
        },
        status: { enum: ['draft', 'published', 'archived'], description: 'Статус посту' },
        created_at: { bsonType: 'date' }
      }
    }
  }
});

d.createCollection('categories', {
  validator: {
    $jsonSchema: {
      bsonType: 'object',
      required: ['name', 'slug', 'created_at'],
      properties: {
        name: { bsonType: 'string', minLength: 2, maxLength: 50 },
        slug: { bsonType: 'string', pattern: '^[a-z0-9-]+$' },
        created_at: { bsonType: 'date' }
      }
    }
  }
});

console.log('База даних:', d.getName());
d.getCollectionInfos().forEach(function (c) {
  const required = c.options.validator.$jsonSchema.required.join(', ');
  console.log('Колекція ' + c.name + ': валідація увімкнена, обов\'язкові поля: ' + required);
});
```

![Створення колекцій з валідацією](https://github.com/user-attachments/assets/46ffa236-d0fc-42ba-9c9b-e952d3a365ae)

### Перевірка валідації

Скрипт `04_validation_test.js` намагається вставити шість некоректних документів: користувача з роллю `hacker`, з невалідним email і занадто коротким іменем, пост із занадто короткими назвою та контентом, пост із недопустимим статусом і категорію зі slug у неправильному форматі. Усі вони мають бути відхилені сервером з помилкою `Document failed validation`, а кількість документів у колекціях не змінюється.

![Перевірка валідації схеми](https://github.com/user-attachments/assets/54fcc233-cc51-4c52-9ccc-c0232f01e8a1)

## 3. Індекси

Скрипт `02_create_indexes.js` створює індекси для пошуку постів за автором, категорією, датою та тегами, а також унікальні й текстовий індекси.

```javascript
const d = db.getSiblingDB('blog_system');

d.users.createIndex({ username: 1 }, { unique: true });
d.users.createIndex({ email: 1 }, { unique: true });
d.users.createIndex({ created_at: -1 });

d.posts.createIndex({ slug: 1 }, { unique: true });
d.posts.createIndex({ 'author.user_id': 1, created_at: -1 });
d.posts.createIndex({ 'category.category_id': 1, status: 1 });
d.posts.createIndex({ status: 1, published_at: -1 });
d.posts.createIndex({ tags: 1 });
d.posts.createIndex({ title: 'text', content: 'text', excerpt: 'text' }, { default_language: 'none' });

d.categories.createIndex({ slug: 1 }, { unique: true });
d.categories.createIndex({ name: 1 }, { unique: true });

['users', 'posts', 'categories'].forEach(function (c) {
  console.log('Індекси колекції ' + c + ':');
  d.getCollection(c).getIndexes().forEach(function (x) {
    console.log('  ' + x.name + (x.unique ? ' (unique)' : ''));
  });
});
```

| Індекс | Призначення |
|--------|-------------|
| `posts: {author.user_id: 1, created_at: -1}` | пости автора, відсортовані за датою |
| `posts: {category.category_id: 1, status: 1}` | пости категорії з фільтром за статусом |
| `posts: {status: 1, published_at: -1}` | стрічка опублікованих постів за датою |
| `posts: {tags: 1}` | пошук за тегом (multikey-індекс по масиву) |
| `posts: {slug: 1}`, `users: {username: 1}`, `users: {email: 1}`, `categories: {slug: 1}`, `categories: {name: 1}` | унікальність ідентифікаторів |
| `posts: text(title, content, excerpt)` | повнотекстовий пошук (`default_language: "none"`, бо стемінгу української мови в MongoDB немає) |

![Створені індекси](https://github.com/user-attachments/assets/a9fe69b8-786c-45f6-a3ad-1f102a64dc91)

## 4. Наповнення базою даних

Скрипт `03_seed_data.js` генерує дані детерміновано (власний генератор псевдовипадкових чисел), тому при повторному запуску вони ідентичні. Створено:

- **20 користувачів:** 2 адміністратори, 12 авторів і 6 читачів;
- **10 категорій:** веброзробка, мобільні додатки, бази даних, DevOps, штучний інтелект, хмарні технології, безпека, UX/UI, архітектура ПЗ, тестування;
- **50 постів** на 25 тем (кожна тема у двох варіантах), кожен має автора, категорію, теги (2 на пост), лічильники переглядів і лайків;
- **283 коментарі** (від 4 до 8 на пост).

Після вставки скрипт оновлює лічильники `statistics.posts_count` у користувачів і категорій та `statistics.comments_count` у користувачів.

![Результат наповнення бази](https://github.com/user-attachments/assets/fb2cf8fd-2df9-4ea0-92e2-38cecb0506aa)

## 5. Агрегаційні запити

Запити виконує скрипт `05_aggregations.js`.

```javascript
const d = db.getSiblingDB('blog_system');

console.log('\n=== 1. Топ 10 авторів за кількістю постів ===');
console.table(d.posts.aggregate([
  { $match: { status: 'published' } },
  { $group: { _id: '$author.user_id', username: { $first: '$author.username' },
              posts_count: { $sum: 1 }, total_views: { $sum: '$statistics.views' },
              total_likes: { $sum: '$statistics.likes' } } },
  { $sort: { posts_count: -1, username: 1 } },
  { $limit: 10 },
  { $project: { _id: 0, username: 1, posts_count: 1, total_views: 1, total_likes: 1,
                avg_views_per_post: { $round: [{ $divide: ['$total_views', '$posts_count'] }, 1] } } }
]).toArray());

console.log('\n=== 2. Популярні категорії за кількістю постів ===');
console.table(d.posts.aggregate([
  { $match: { status: 'published' } },
  { $group: { _id: '$category.category_id', category_name: { $first: '$category.name' },
              posts_count: { $sum: 1 }, total_views: { $sum: '$statistics.views' },
              avg_likes: { $avg: '$statistics.likes' } } },
  { $sort: { posts_count: -1, category_name: 1 } },
  { $project: { _id: 0, category_name: 1, posts_count: 1, total_views: 1,
                avg_likes: { $round: ['$avg_likes', 2] } } }
]).toArray());

console.log('\n=== 3. Статистика коментарів ===');
console.table(d.posts.aggregate([
  { $match: { status: 'published' } },
  { $group: { _id: null, total_posts: { $sum: 1 },
              total_comments: { $sum: '$statistics.comments_count' },
              avg_comments_per_post: { $avg: '$statistics.comments_count' },
              max_comments: { $max: '$statistics.comments_count' },
              min_comments: { $min: '$statistics.comments_count' } } },
  { $project: { _id: 0, total_posts: 1, total_comments: 1,
                avg_comments_per_post: { $round: ['$avg_comments_per_post', 2] },
                max_comments: 1, min_comments: 1 } }
]).toArray());

console.log('\n=== 4. Розподіл постів за тегами (топ 10) ===');
console.table(d.posts.aggregate([
  { $match: { status: 'published' } },
  { $unwind: '$tags' },
  { $group: { _id: '$tags', count: { $sum: 1 }, avg_views: { $avg: '$statistics.views' } } },
  { $sort: { count: -1, _id: 1 } },
  { $limit: 10 },
  { $project: { _id: 0, tag: '$_id', posts_count: '$count', avg_views: { $round: ['$avg_views', 0] } } }
]).toArray());
```

### Топ 10 авторів за кількістю постів

| username | posts_count | total_views | total_likes | avg_views_per_post |
|----------|------------:|------------:|------------:|-------------------:|
| ivan_developer | 8 | 3885 | 400 | 485.6 |
| oleksandr_devops | 8 | 4343 | 393 | 542.9 |
| bohdan_mobile | 6 | 2572 | 217 | 428.7 |
| kateryna_qa | 6 | 1544 | 319 | 257.3 |
| olena_backend | 5 | 1922 | 204 | 384.4 |
| dmytro_cloud | 4 | 857 | 231 | 214.2 |
| serhii_security | 4 | 1556 | 186 | 389 |
| sofiia_arch | 3 | 2580 | 146 | 860 |
| andrii_data | 2 | 652 | 169 | 326 |
| maria_frontend | 2 | 584 | 146 | 292 |

Найбільше постів написали `ivan_developer` та `oleksandr_devops` (по 8). За середньою кількістю переглядів на пост лідирує `sofiia_arch` (860), хоча в неї лише 3 пости.

### Популярні категорії

| category_name | posts_count | total_views | avg_likes |
|---------------|------------:|------------:|----------:|
| Веброзробка | 8 | 4531 | 43.88 |
| DevOps | 6 | 2280 | 47.83 |
| Бази даних | 6 | 2586 | 37.17 |
| Безпека | 6 | 2298 | 76.83 |
| UX/UI | 4 | 2021 | 60.25 |
| Архітектура ПЗ | 4 | 1508 | 49 |
| Мобільні додатки | 4 | 1029 | 36.75 |
| Тестування | 4 | 1612 | 60.75 |
| Хмарні технології | 4 | 973 | 38.25 |
| Штучний інтелект | 4 | 1829 | 45.75 |

Найбільше постів у категорії «Веброзробка» (8), найвища середня кількість лайків у категорії «Безпека» (76,83).

### Статистика коментарів

| total_posts | total_comments | avg_comments_per_post | max_comments | min_comments |
|------------:|---------------:|----------------------:|-------------:|-------------:|
| 50 | 283 | 5.66 | 8 | 4 |

### Розподіл постів за тегами (топ 10)

| tag | posts_count | avg_views |
|-----|------------:|----------:|
| javascript | 8 | 566 |
| security | 6 | 383 |
| architecture | 4 | 377 |
| cloud | 4 | 243 |
| docker | 4 | 332 |
| mobile | 4 | 257 |
| python | 4 | 457 |
| react | 4 | 471 |
| sql | 4 | 183 |
| testing | 4 | 403 |

![Результати агрегаційних запитів](https://github.com/user-attachments/assets/95a03414-540b-4b6e-8583-57744996156b)

## 6. Використання індексів

Скрипт `06_index_usage.js` виконує `explain("executionStats")` для пошуку постів за автором, категорією, датою та тегом.

```javascript
const d = db.getSiblingDB('blog_system');

function run(label, cursor) {
  const e = cursor.explain('executionStats');
  const es = e.executionStats;
  const wp = e.queryPlanner.winningPlan;
  let p = wp.queryPlan || wp;
  const stages = [];
  while (p) {
    stages.push(p.stage + (p.indexName ? '(' + p.indexName + ')' : ''));
    p = p.inputStage;
  }
  return { query: label, plan: stages.join(' > '), returned: es.nReturned,
           docsExamined: es.totalDocsExamined, keysExamined: es.totalKeysExamined, timeMs: es.executionTimeMillis };
}

const author = d.users.findOne({ role: 'author' });
const category = d.categories.findOne({ slug: 'databases' });
const since = new Date('2026-10-01T00:00:00Z');

console.table([
  run('за автором ' + author.username,
      d.posts.find({ 'author.user_id': author._id }).sort({ created_at: -1 })),
  run('за категорією "' + category.name + '"',
      d.posts.find({ 'category.category_id': category._id, status: 'published' })),
  run('за датою (після 2026-10-01)',
      d.posts.find({ status: 'published', published_at: { $gte: since } }).sort({ published_at: -1 })),
  run('за тегом "mongodb"', d.posts.find({ tags: 'mongodb' }))
]);
```

| Запит | План | Повернуто | Переглянуто документів | Переглянуто ключів | Час, мс |
|-------|------|----------:|-----------------------:|-------------------:|--------:|
| за автором `ivan_developer` | FETCH > IXSCAN (`author.user_id_1_created_at_-1`) | 8 | 8 | 8 | 0 |
| за категорією «Бази даних» | FETCH > IXSCAN (`category.category_id_1_status_1`) | 6 | 6 | 6 | 0 |
| за датою (після 2026-10-01) | FETCH > IXSCAN (`status_1_published_at_-1`) | 17 | 17 | 17 | 0 |
| за тегом `mongodb` | FETCH > IXSCAN (`tags_1`) | 2 | 2 | 2 | 0 |

Усі чотири запити використовують індекс (`IXSCAN`), а кількість переглянутих документів дорівнює кількості повернутих. Без індексів MongoDB довелося б переглядати всі 50 документів колекції (`COLLSCAN`). Через малий обсяг даних час виконання округлюється до 0 мс, тож перевагу індексів добре видно саме за кількістю переглянутих документів, а на великих обсягах вона перетворюється на різницю в часі.

![Використання індексів](https://github.com/user-attachments/assets/befd1427-0056-4967-bbf5-b2b8017052b3)

## 7. Вебінтерфейс

Браузер не може напряму звертатися до MongoDB, тому використано серверний прошарок на Express.js (`blog-app/server.js`). Сервер один раз підключається до бази й віддає опубліковані пости у форматі JSON за адресою `/api/posts`, а також роздає статичну сторінку `public/index.html`.

```javascript
const express = require('express');
const { MongoClient } = require('mongodb');

const app = express();
const client = new MongoClient('mongodb://localhost:27017');

app.use(express.static('public')); // у цій теці лежить index.html

app.get('/api/posts', async (req, res) => {
  try {
    const posts = await client.db('blog_system').collection('posts')
      .find({ status: 'published' })
      .sort({ created_at: -1 })
      .limit(50)
      .toArray();
    res.json(posts);
  } catch (error) {
    console.error(error);
    res.status(500).json({ error: 'Не вдалося отримати пости' });
  }
});

client.connect().then(() => {
  app.listen(3000, () => console.log('Сервер працює: http://localhost:3000'));
});
```

Клієнтська сторінка (`public/index.html`) завантажує пости з `/api/posts` і відображає їх картками (зображення, назва, автор, категорія, кількість переглядів, уривок і теги). Є пошук за назвою, уривком і тегами. Клік по картці відкриває вікно з повним текстом, лічильниками й коментарями поста. Усі значення з бази перед вставкою в HTML екрануються функцією `esc()` для захисту від XSS. Якщо API недоступне, сторінка показує резервні демонстраційні дані.

**Список постів:**

![Список постів](https://github.com/user-attachments/assets/e37912a2-373d-4fc1-823d-c39663877f22)

**Деталі поста з коментарями:**

![Деталі поста](https://github.com/user-attachments/assets/e5ed4ff9-8d4b-4dae-9cd2-9cd33ba49956)

## Висновки

1. Спроєктовано документну схему блог-системи з трьох колекцій (`users`, `posts`, `categories`) за гібридною моделлю: коментарі вбудовано в пости, автор і категорія вбудовані частково з посиланнями на основні колекції, лічильники зберігаються в документах.
2. Колекції створено з валідацією `$jsonSchema` (обов'язкові поля, типи, довжини, шаблони, перелічення). Перевірка показала, що некоректні документи відхиляються сервером.
3. База наповнена реалістичними даними: 20 користувачів, 10 категорій, 50 постів і 283 коментарі.
4. Агрегаційні запити дали статистику за авторами, категоріями, коментарями та тегами, наприклад середня кількість коментарів на пост становить 5,66.
5. Створено індекси за автором, категорією, датою, тегами та текстом, а також унікальні індекси. Аналіз `explain` показав, що пошук використовує `IXSCAN` і переглядає лише потрібні документи.
6. Реалізовано вебінтерфейс на Express і HTML/JavaScript, який відображає список постів і детальну сторінку з коментарями, отримуючи дані з MongoDB.

Документний підхід виявився зручним для читання постів: усе потрібне для відображення поста міститься в одному документі й отримується одним запитом без об'єднань. Ціною цього є дублювання окремих полів (наприклад, `username`), які доводиться синхронізувати при змінах.

Труднощі: MongoDB для Fedora не має офіційних пакетів, тому її запущено в контейнері Podman; для повнотекстового пошуку українською довелося вказати параметр `default_language: "none"` у текстовому індексі, оскільки української мови серед підтримуваних немає.
