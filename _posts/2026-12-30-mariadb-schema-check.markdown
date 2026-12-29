---
layout: post
title:  "MariaDB Schema Check"
date:   2026-12-30 00:44:00 +0100
categories: how-to docker db
tags: ["docker", "db"]
---

This is just a quick snippet that helped me solved a problem while upgrading Nextcloud.

Apparently there was an old index making trouble on the database - normally I don't do anything on Nextcloud's DB but I'm always happy to learn about databases I don't usually work with.

The message error was:

>> The database schema does not match what is expected for the installed version:
>>  - oc_sharing_share_recipients: unexpected index 'UNIQ_73[...]'.

I ran into it while running ```docker exec --user <username> nextcloud php occ upgrade```. 

Although Nextcloud was accessible, it was running on maintenance mode. I was able to turn the maintenance mode off but either way the instance was not reachable.

This is how I solved it:

* Turn maintenance mode off - otherwise the next commands won't be available: ```docker exec --user <username> <nc_containername> php occ maintenance:mode --off``` (you might skip this step if your instance wasn't being upgraded - you can check the status of the instance anytime with ```docker exec --user <username> nextcloud php occ status```).

* Check DB schema to inspect the problem: ```docker exec --user <username> <nc_containername> php occ db:schema:check -v```

* Perform a DB dump before dropping/changing anything: ```docker exec <db_containername> mysqldump -u <db_user> -p --single-transaction --routines --triggers <db_name> > ~/nextcloud/nextcloud-db-$(date +%F).sql```

* Log into the DB and do any necessary checks depending on the error information you have (```docker exec -it <db_containername> mariadb -u <db_user> -p <db_name>```)

* Check the index: ```SHOW INDEX FROM oc_sharing_share_recipients;```

* Check DDL to see how index and other constraints are built: ```SHOW CREATE TABLE oc_sharing_share_recipients\G```

> The data definition showed that **no foreign key was referencing** the faulty index. There was also another key covering the same columns, so it was safe to delete (**overlapping index**). There are however a couple of extra checks to be 100% sure about this.
{: .prompt-info }

* Check if the index is a duplicate of/overlapping another one (ie. they cover the same columns and have the same uniqueness):

```console
SELECT
  INDEX_NAME,
  NON_UNIQUE,
  INDEX_TYPE,
  GROUP_CONCAT(COLUMN_NAME ORDER BY SEQ_IN_INDEX) AS columns
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = DATABASE()
  AND TABLE_NAME = 'oc_sharing_share_recipients'
GROUP BY INDEX_NAME, NON_UNIQUE, INDEX_TYPE
ORDER BY columns, INDEX_NAME;
```

* Check if any foreign key references the index:

```console
SELECT CONSTRAINT_NAME, COLUMN_NAME, REFERENCED_TABLE_NAME, REFERENCED_COLUMN_NAME
FROM information_schema.KEY_COLUMN_USAGE
WHERE TABLE_SCHEMA = DATABASE()
  AND TABLE_NAME = 'oc_sharing_share_recipients'
  AND REFERENCED_TABLE_NAME IS NOT NULL;
```

* Check for collisions before dropping the index - the query should return an **empty set**:

```console
SELECT share_id, recipient_class_id, recipient_value, COUNT(*) AS cnt
FROM oc_sharing_share_recipients
GROUP BY share_id, recipient_class_id, recipient_value
HAVING COUNT(*) > 1;
```

* Drop the index:

```console
ALTER TABLE oc_sharing_share_recipients
  DROP INDEX UNIQ_734[...];
EXIT;
```

* Check the DB schema again: ```docker exec --user <username> <nc_containername> php occ db:schema:check -v```. It should print *"The live database schema matches the expected schema."*

That's all. Nextcloud should be reachable again.
