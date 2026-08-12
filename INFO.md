# Project

## 01 - Setup
[https://www.youtube.com/watch?v=43xmaSJbEVs&t=145s]

```
npm create t3-app@latest
...
◇  What will your project be called?
│  figma-clone
│
◇  Will you be using TypeScript or JavaScript?
│  TypeScript
│
◇  Will you be using Tailwind CSS for styling?
│  Yes
│
◇  Would you like to use tRPC?
│  No
│
◇  What authentication provider would you like to use?
│  NextAuth.js
│
◇  What database ORM would you like to use?
│  Prisma
│
◇  Would you like to use Next.js App Router?
│  Yes
│
◇  What database provider would you like to use?
│  PostgreSQL
│
◇  Would you like to use ESLint and Prettier or Biome for linting and formatting?
│  ESLint/Prettier
│
◇  Should we initialize a Git repository and stage the changes?
│  Yes
│
◇  Should we run 'npm install' for you?
│  Yes
│
◆  What import alias would you like to use?
│  ~/
```

```

psql -U postgres
...
postgres=# CREATE DATABASE handboog_scores5_db; 
postgres=# CREATE USER handboog_scores_user WITH ENCRYPTED PASSWORD 'WXYZ&6789'; 
postgres=# GRANT ALL PRIVILEGES ON DATABASE handboog_scores5_db TO handboog_scores_user; 
postgres=# \c handboog_scores5_db postgres;
You are now connected to database "handboog_scores5_db" as user "postgres"
handboog_scores5_db=# GRANT ALL ON SCHEMA public TO handboog_scores_user; 
handboog_scores5_db=# ALTER USER handboog_scores_user CREATEDB;
```

