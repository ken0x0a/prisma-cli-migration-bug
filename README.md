## Step to reproduce

```sh
bun install
bun prisma migrate dev
```

## Bug detail

```prisma
model User {
  id        Int @id @default(autoincrement())
  createdAt Int @default(dbgenerated("(CAST(unixepoch('subsec') AS INTEGER))"))
}
```

generates the following SQL.

```sql
-- CreateTable
CREATE TABLE "User" (
    "id" INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    "createdAt" INTEGER NOT NULL DEFAULT (CAST(unixepoch('subsec') AS INTEGER))
);
```

But, if I execute `prisma db pull` command after migrating the above SQL, the above Prisma schema model changes to the following.

```prisma
model User {
  id        Int @id @default(autoincrement())
  createdAt Int @default(dbgenerated("CAST(unixepoch('subsec') AS INTEGER)")) // parentheses disappeared!!
}
```

Due to this internal introspection result,
without changing "schema.prisma" at all,
a new "migration.sql" is generated with the following content.

```sql
-- RedefineTables
PRAGMA defer_foreign_keys=ON;
PRAGMA foreign_keys=OFF;
CREATE TABLE "new_User" (
    "id" INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    "createdAt" INTEGER NOT NULL DEFAULT (CAST(unixepoch('subsec') AS INTEGER))
);
INSERT INTO "new_User" ("createdAt", "id") SELECT "createdAt", "id" FROM "User";
DROP TABLE "User";
ALTER TABLE "new_User" RENAME TO "User";
PRAGMA foreign_keys=ON;
PRAGMA defer_foreign_keys=OFF;
```

