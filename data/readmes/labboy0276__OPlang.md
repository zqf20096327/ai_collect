# OPlang

**The Overpowered Programming Language**

Built for AI to write. Engineered for speed.

[![Tests](https://github.com/labboy0276/OPlang/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/labboy0276/OPlang/actions/workflows/tests.yml)

OPlang is a programming language and web framework for building web apps with AI. Describe the app you want, including who should have access to what. The AI writes the code, and the compiler flags mistakes like a database query that forgets to check who owns a record.

OPlang compiles your app to Rust, then builds a single native executable. You can deploy it to your own server with one command.

**[Try it](#try-it)** · [Have AI build your site](#have-ai-build-your-site) · [Put it online](#put-it-online) · [What does not compile](#what-does-not-compile) · [Speed](#speed) · [What it cannot do yet](#what-it-cannot-do-yet)

> **Early preview**
>
> OPlang hasn't been used in production or independently reviewed by a security expert. Use test data only.

## The compiler is the reviewer

Imagine you're building a notes app. Alice signs in and opens a note. If she changes the note ID in the URL, what stops her from reading Bob's private notes?

The key is `for user` in the database query below.

```
route GET "/notes/{id: Id<Note>}" access signed_in(user) uses db.read {
  let note = db.one(Note for user where .id == id)?
  return page(note.title, <article><h1>{note.title}</h1><p>{note.body}</p></article>)
}
```

Here, `access signed_in(user)` requires Alice to sign in. The query uses `for user` to look for the note among those Alice is allowed to read.

If the AI leaves out `for user`, the compiler rejects the query and explains how to fix it.

```
notes.opl:2:14: OP301: Note rows belong to `owner`, but this does not limit itself to the signed-in user.
    help: Write `Note for user`, or `Note any_owner` if this is meant to cross accounts. If others may do this too, say who in the table, like `read by everyone where .published`.
```

### Define sharing rules once

What if Bob wants to share a note with Alice? You can define that policy on the `Note` table so every route uses the same rules.

```
table Note owned by owner {
  owner: Id<User> cascade
  title: Text max 200
  body: Text max 10_000
  read by Share.person
  change .title, .body by Share.person where .can_edit
}
```

When Bob shares a note with Alice, she can read it. She can edit the title and body only if Bob grants her editing permission (`can_edit`). The route above stays exactly the same.

### Review what the AI built

You can check who has access without reading every line of code.

- `oplang explain` describes what data the app stores, who can read or change it, and who receives email.
- `oplang changes` compares versions so you can spot changes in behavior, including newly granted permissions.

## What's built in

- **Accounts and permissions** — Sign-up, sign-in, password resets, email verification, and sign-in links. Keep data private, share it with individuals or teams, or grant access to admins, the public, or anyone with a secret link.
- **Databases** — Store app data in PostgreSQL with search, totals, table relationships, and rules for status changes. Update schemas while the app runs, or connect to existing PostgreSQL, MySQL, and MariaDB tables and user accounts.
- **Pages and APIs** — Build server-rendered pages, forms, file uploads, JSON APIs, feeds, and sitemaps.
- **Live updates** — Build chat, shared boards, search as you type, and drag-and-drop lists without writing your own JavaScript. OPlang supplies the browser code.
- **Interactive components** — Add maps, charts, and a text editor. Run third-party scripts in isolated frames with the data you choose to share.
- **Analytics and spam prevention** — Count visits on the server without tracking cookies. Deter automated form submissions with a short browser calculation instead of a CAPTCHA.
- **Background work** — Send email, schedule recurring jobs, call external APIs, and receive webhooks.
- **Money, dates, and time** — Use exact decimal arithmetic, handle time zones, and format dates and amounts in 94 languages.
- **Self-hosting** — Deploy with HTTPS, roll out updates without downtime, keep encrypted daily backups, and move your app to another server.

## Try it

You need [Docker](https://docs.docker.com/get-started/get-docker/). It works on Linux, on a Mac, and on Windows in WSL. It was tried the most on Linux. On a Mac, so far only with an Intel processor and [Colima](https://github.com/abiosoft/colima).

```sh
curl -fsSL https://github.com/labboy0276/OPlang/releases/latest/download/install.sh | sh
oplang new my-shop
cd my-shop
oplang demo
```

The first line puts one file, `oplang`, into `~/.local/bin`. It needs no root, and says what to do when your terminal does not find it. `oplang demo` downloads about 500 MB the first time: Rust and Postgres, in Docker. Once it says `Listening`, open http://localhost:8080. Ctrl+C stops it, and what was saved in there is gone.

So far that is one empty page. Next, an AI makes a site out of it. Or look at one that is finished: a [notes app](examples/notes) with accounts and sharing, an [issue tracker](examples/tracker), and a [blog](examples/blog) with drafts and search. An AI wrote most of the last two, after reading only the guide.

```sh
git clone https://github.com/labboy0276/OPlang
oplang demo OPlang/examples/notes      # make two accounts in two browsers, and share a note
oplang explain OPlang/examples/notes   # what the app can do, in plain English
```

`oplang help` lists all commands. `oplang update` gets the newest version, and never runs by itself. [All versions](https://github.com/labboy0276/OPlang/releases) are on GitHub, with what is new in each.

## Have AI build your site

1. Run `git init` in the folder that `oplang new` made. Then OPlang can compare versions later.
2. Start an AI there that can run commands, such as Claude Code, and say what you want:

   ```
   Read AGENTS.md first. Then build this site:

   A site for our tennis club. Members sign in and reserve a court for an hour, at most
   two weeks ahead. They see who has reserved what, but only change their own. The board
   can cancel any reservation, and then the member gets a mail.
   ```

   `AGENTS.md` came with the folder. It tells the AI how to learn OPlang, to check its work after every change, and to test that nobody sees what they should not.
3. Try it with `oplang demo`, and look at what `oplang explain` says.
4. Commit it. After the next change, `oplang changes` says what is different.

In a chat app that cannot run commands, attach [GUIDE.md](GUIDE.md), save what it writes, and give it back what `oplang check` says. [BEST_PRACTICES.md](BEST_PRACTICES.md) says how to ask, what to look at yourself, and what to do before a site goes online.

While you try a site out, `oplang demo` starts it again after every change to a file, and the pages that you have open then show the new version. It reads its settings from a file `.env` in its folder, with lines like `APP_SHOP_NAME=My shop`. Keep that file out of git, as the `.gitignore` in there does. `openssl rand -hex 32` makes a good secret key.

`oplang run` does the same with a database of your own, so what is saved stays. With Docker Desktop, that needs a setting: Settings → Resources → Network → **Enable host networking**. In `oplang demo`, a site gets to a database on your own computer at `host.docker.internal` there, not at `localhost`.

## Put it online

```sh
oplang deploy root@203.0.113.7 example.com
```

You need a server that you can reach with `ssh`, and a domain that leads to it. Debian, Ubuntu, AlmaLinux, Rocky Linux, CentOS Stream and Fedora will do. This tests the app, builds it, and sets up the rest: HTTPS, Postgres, and a service that starts again after a crash. Run it again for a new version. Visitors do not notice, and when the new one does not work, they keep the old one.

[SERVER.md](SERVER.md) has the details, and also backups, moving to another server, and every setting.

## What does not compile

- A route that does not say who may use it
- A query on someone's data, or on accounts, that does not ask what the signed-in user may do (unless it says `any_owner`)
- A change to something shared that its table lets nobody but the owner make
- A row that points to something which the visitor chose, like a project, without asking whether they may see that
- A table that points to a person, but does not say whose its rows are
- Text put into a page, an address or a query without being made safe
- A password or secret key that is shown, logged or sent, and a key written in the code or in a file that everyone can open
- A character that nobody can see, because with it a program can look different from what it does
- Code that uses the database, clock or log without declaring it
- A link, form or picture that leads to a route or file that does not exist, or a form that lacks a field which the route needs
- A call to another server that is not declared, or that lets a visitor choose where it goes
- A link that changes data
- A database read inside a loop, one that could load a whole table, or one that searches all of it because an index is missing
- A row that is loaded, changed and saved while someone else could change it too
- A status that changes when nothing says which one may follow which. Once it does, the database refuses every other step, so nothing that was rejected gets paid
- A division that has no answer when there is nothing to count
- A field, button, link or picture without a text for people who cannot see it

## Speed

Requests per second on one laptop core (two hardware threads), 64 connections. Median of 5 runs, in random order.

| | No database | One row | 50 rows |
| --- | --- | --- | --- |
| **OPlang** | **143,242** | **84,411** | **22,683** |
| OPlang without its speed recording | 120,134 | 73,765 | 21,941 |
| The same design, hand-written in Rust | 119,576 | 74,812 | 21,297 |
| Rust: Axum, tuned database access | 114,141 | 54,455 | 19,959 |
| Rust: Axum + sqlx, as usually written | 116,618 | 25,933 | 11,780 |
| Node: Fastify + pg | 31,250 | 12,769 | 3,781 |

The speed recording (profile-guided optimization, PGO) comes with OPlang and is used by every `oplang build` and `deploy`, but so far only from one x86-64 processor to another, not with ARM. It was made from two example apps, with and without files and calls to other services, and not from these pages. The other Rust programs here do not use PGO. They could, and would probably gain from it too, so compare them with the second row.

Read this with care. These are three small read-only pages, measured by the author of the language, on one machine with the database next to it, and without HTTPS, which Caddy adds in front. The same program can vary by 15% between runs, so ignore small differences. In a real app, slow queries matter more than any of this. Measured on 2026-12-29, for version 0.1.0.

## What it cannot do yet

- **Run scripts of your own in the page itself.** Parts of a page can change by themselves, and maps, charts, editors and scripts of others run in a cage, which gives back one value. Google Analytics, ads, and messages that arrive when the page is closed do not work. [TODO.md](TODO.md#6a-scripts-of-others-kept-in-a-cage) says why.
- **Take over a React or Vue app as it is.** It has to be written again, page by page. [BEST_PRACTICES.md](BEST_PRACTICES.md) says how to go about that.
- **Use packages.** An app has what OPlang has, and can call other services over HTTPS.
- **Make mobile or desktop apps.** It can be the server for one, with a JSON API.
- **Keep its own tables anywhere but in Postgres.** It works with tables of other programs in MySQL and MariaDB too, but not in SQL Server, Oracle or SQLite.
- **Set up more than one server for a site.** Several can share a database, but `deploy` only looks after one.

[SPEC.md](SPEC.md#known-gaps) lists what it does not protect against, and [TODO.md](TODO.md) what comes next.

## How it works

`.opl` files → the OPlang compiler checks them → Rust → one native program. `oplang` checks and explains programs by itself, and does the rest in Docker. A program is built outside of its folder, in a Docker volume named `oplang-build`, so a ready-made build that came with a folder from someone else is never used. `docker volume rm oplang-build` gives the space back, and then the next build takes a few minutes.

| To read | |
| --- | --- |
| [GUIDE.md](GUIDE.md) | The whole language, in one file. Written for AI, but people can read it too |
| [BEST_PRACTICES.md](BEST_PRACTICES.md) | How to get a good and safe site out of an AI, and what to look at yourself |
| [SERVER.md](SERVER.md) | Putting a site online, looking after it, backups and settings |
| [TODO.md](TODO.md) | What is done, and what comes next |
| [SPEC.md](SPEC.md) | Why it is the way it is, what it protects against, the known gaps, and how well AI does with it |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to change OPlang itself, and how to run its tests |
| [SECURITY.md](SECURITY.md) | Where to go with a security hole, without telling everyone |

## License

Copyright 2026 the OPlang authors. OPlang is free software under the [Apache License 2.0](LICENSE). How dates and amounts look in each language comes from the Unicode CLDR, which has [a license of its own](LICENSE-UNICODE).

A program that you build contains OPlang's runtime and about 100 other open-source libraries. Running it on your own server asks nothing of you. When you give the program itself to others, their license notices have to go with it. `oplang notices <folder> -o NOTICES.txt` writes them down.
