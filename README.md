# BlogPanel

**TR** · [English below](#blogpanel-1)

Kullanıcıların kayıt olup yazı paylaşabildiği, yazılara kategori ve etiket ekleyebildiği küçük bir blog yönetim paneli. Backend NestJS ile, arayüz React ile yazıldı.

## Özellikler

- Kullanıcı kaydı ve girişi
- Yazı ekleme, listeleme, düzenleme ve silme (silme yalnızca admin)
- Kategoriler ve etiketler (bir yazının tek kategorisi, birden çok etiketi olabilir)
- Yönetici (admin) rolü

## Teknolojiler

- **Backend:** NestJS, TypeORM, PostgreSQL, class-validator
- **Frontend:** React, Vite

## Kurulum

### Backend

```bash
cd backend
cp .env.example .env     # DATABASE_URL değerini kendi PostgreSQL adresinle doldur
npm install
npm run start:dev        # http://localhost:3000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

## API

| Yol | Açıklama |
|---|---|
| `POST /users/register`, `POST /users/login` | Kayıt ve giriş |
| `GET/POST /posts`, `GET/PATCH/DELETE /posts/:id` | Yazılar |
| `GET/POST /categories` | Kategoriler |
| `GET/POST /tags` | Etiketler |

## Not

Bu bir öğrenme projesidir. Kimlik doğrulama ve yetkilendirme basit tutuldu (şifreler hash'lenmiyor, rol kontrolü basit bir başlık üzerinden yapılıyor). Gerçek bir ortamda kullanılmamalıdır.

---

# BlogPanel

A small blog management panel where users can register, publish posts and organise them with categories and tags. The backend is built with NestJS and the frontend with React.

## Features

- User registration and login
- Create, list, edit and delete posts (deleting is admin-only)
- Categories and tags (a post has one category and can have many tags)
- Admin role

## Tech

- **Backend:** NestJS, TypeORM, PostgreSQL, class-validator
- **Frontend:** React, Vite

## Getting started

### Backend

```bash
cd backend
cp .env.example .env     # set DATABASE_URL to your own PostgreSQL connection string
npm install
npm run start:dev        # http://localhost:3000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

## API

| Route | Description |
|---|---|
| `POST /users/register`, `POST /users/login` | Register and log in |
| `GET/POST /posts`, `GET/PATCH/DELETE /posts/:id` | Posts |
| `GET/POST /categories` | Categories |
| `GET/POST /tags` | Tags |

## Note

This is a learning project. Authentication and authorisation are intentionally simple (passwords are not hashed and the admin check uses a plain request header), so it should not be used in production.
