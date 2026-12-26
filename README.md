# Club Management System

Senior project (CSC 498) at Independent University, Bangladesh, 2023. A website for a university's student clubs. At its heart is the paperwork nobody enjoys: getting an event approved.

Before a club can hold an event, many offices have to agree. Here the club applies once, each office answers in the same place, and everyone can see how far the application is.

## The approval flow

```mermaid
flowchart LR
    A[Club applies<br/>and attaches a PDF] --> B{Offices the event needs<br/>IT, facilities, security,<br/>finance and others}
    A --> C{Always asked<br/>student activities office,<br/>dean, vice chancellor}
    B --> D[Approve or decline,<br/>with a comment]
    C --> D
    D --> E[Progress bar<br/>for the club]
```

## Who does what

| Role | Can |
|---|---|
| Student | See events, workshops and recruitment posts, and ask for an account |
| Club admin | Manage members and posts, apply for events, follow the progress |
| Official | Approve or decline applications for their own office |
| Super admin | Manage users and clubs, accept new accounts |

## Data model

![Diagram of students, clubs, club admins, posts, applications and reviewers](Diagrams/ERD/ERD.jpeg)

The [process diagrams](Diagrams/BPMN%202.0), [class diagram](Diagrams/Class%20Diagram) and [wireframes](Diagrams/Wireframes) are in `Diagrams/`.

## Run it

Built with Laravel 9, MySQL and Bootstrap 5. You need PHP 8.0 or 8.1, Composer and MySQL.

```bash
git clone https://github.com/AzwadBhuiyan/Club-Management-System-CMS.git
cd "Club-Management-System-CMS/Club Management System"
composer install
cp .env.example .env              # then fill in your database details
php artisan key:generate
mysql -u root -p -e "CREATE DATABASE cms"
mysql -u root -p cms < "SQL file/cms.sql"
php artisan serve
```

Sign in as `admin@example.com`, `chess@example.com` (club admin), `facilities@example.com` (official) or `student@example.com`. The password is `demo1234`. All people in the sample data are made up.

## Looking back

The code is still as we handed it in. It showed the idea well, but I would not let anyone use it like this. With what I know about security now, I would change these first:

1. **Passwords are stored and compared as plain text.** Laravel hashes them with one line. We did that for sign-up requests, and then not at login.
2. **Pages trust the menu.** A student does not see the admin links, but the addresses behind them never check the role.
3. **The right to approve hangs on a name.** The system takes the account's *name* and adds `_status` to find the column to fill in. An account called `vc` would answer for the vice chancellor. It should depend on the role and the office.
4. **Deleting works through a plain link,** so another website could trigger it.
5. **Every club has its own database table.** One table of members with a club column would do.

I fixed the same kind of access problems, with tests, in an older project: [Lost and Found](https://github.com/AzwadBhuiyan/Lost-And-Found).

## Team

Azwad Bhuiyan, [Rahat Karim](https://github.com/RahatKarim1795) and [Arko Ahmed](https://github.com/ArkoAhmed731).
