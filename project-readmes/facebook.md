# Facebook Clone - Social Network (Laravel 12)

A social network built on Laravel 12: posts, comments, reactions, friendships, groups, pages, blocking, and a real-time messenger.

## Features

- **Accounts:** register, login, email verification, password reset, profile with avatar, bio and profile lock.
- **Posts:** text, photo and video posts with chunked uploads and a queued video-processing job; shares of an original post; per-group and per-page posts.
- **Engagement:** reactions (like/love/etc.), threaded comments built as recursive tree components.
- **Friendships:** requests, incoming, outgoing, suggestions, unfriend, and user blocking.
- **Groups and Pages:** create, join/leave, members, and their own post feeds.
- **Messenger:** conversations, messages, attachments, typing indicators and read receipts broadcast over Laravel Reverb (WebSockets) with Laravel Echo and Pusher protocol.
- **Notifications:** database notifications with a bell dropdown.
- **Search:** full-text indexes across users, posts, groups and pages.
- **Settings:** dark/light theme, language/locale switching, and SEO metadata.

## Stack

- PHP 8.2, Laravel 12
- Laravel Reverb for WebSockets, Laravel Echo + Pusher JS on the client
- Tailwind CSS 4 with Vite 7
- MySQL
- PHPUnit, Laravel Pint
- Docker image for the Reverb server (`Dockerfile.reverb`) and a GitHub Actions deploy workflow

## Run it locally

```bash
git clone https://github.com/mahmoudabdallatief/facebook.git
cd facebook
composer install
npm install
cp .env.example .env
php artisan key:generate
# set DB_* and REVERB_* in .env, then:
php artisan migrate
npm run dev
php artisan serve
php artisan reverb:start   # in a second terminal, for the messenger
```

## Notes

This is the largest project in my portfolio and the one I would walk through in an interview: it has around 60 commits and covers authorisation, file and video handling, real-time events and a full data model (users, friendships, posts, media, reactions, comments, conversations, messages, groups, pages, blocks).

A short demo video is linked from my portfolio.
