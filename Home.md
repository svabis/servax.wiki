Welcome to the servax wiki!
For UTF-8 use in DATABASE !!!
ALTER DATABASE django_db CHARACTER SET utf8 COLLATE utf8_unicode_ci;

ALTER TABLE django_db.kameras CONVERT TO CHARACTER SET utf8 COLLATE utf8_unicode_ci;

----------------------------------------------------------

SHOW FULL COLUMNS FROM django_db.django_admin_log;

ALTER TABLE django_db.django_admin_log MODIFY change_message longtext CHARACTER SET utf8 COLLATE utf8_unicode_ci;

ALTER TABLE django_db.django_admin_log MODIFY object_id longtext CHARACTER SET utf8 COLLATE utf8_unicode_ci;

ALTER TABLE django_db.django_admin_log MODIFY object_repr VARCHAR(200) CHARACTER SET utf8 COLLATE utf8_unicode_ci NOT NULL;

----------------------------------------------------------

MariaDB [forum]> SET FOREIGN_KEY_CHECKS = 0; MariaDB [forum]> TRUNCATE table "name"; MariaDB [forum]> SET FOREIGN_KEY_CHECKS = 1;

mysqldump -u YourUser -p YourDatabaseName > wantedsqlfile.sql