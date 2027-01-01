# Magento 2 Upgrade

## 1. List Installed Patches

List all currently applied Adobe Quality Patches.

### Commands

```bash
vendor/bin/magento-patches status | grep Applied
```

## 2. Take Database Backup

Take a full database backup before starting the upgrade.

### Commands

```bash
mysqldump -u magento -p magento > database-backup.sql
```

## 3. Take Code Backup

Take a backup of the Magento codebase.

Include the following:
- `app`
- `composer.json`
- `composer.lock`
- Custom modules
- Configuration files

## 4. Check Current Environment

Verify the installed versions of:

- PHP
- Composer
- MariaDB
- OpenSearch
- RabbitMQ

### Commands

```bash
php -v
composer --version
mariadb --version
```

## 5. Update Docker Stack

Update PHP and other required Docker services according to the target Magento version.

### Commands

```bash
docker compose build
docker compose up -d
```

## 6. Update composer.json

Update the Magento version and compatible dependencies in `composer.json`.

Run the following command to update the root Composer configuration for Magento 2.4.9 without updating or installing dependencies.

```bash
composer require-commerce magento/product-community-edition 2.4.9 --no-update
```

## 7. Run Composer Update

Update dependencies and generate the new `composer.lock` file.

### Commands

```bash
composer update
```

## 8. Apply Patches

Check the compatibility of previously installed patches with the target Magento version.

### Commands

```bash
vendor/bin/magento-patches status | grep Applied
```

Reapply only the required patches.

## 9. Run Magento Commands

Run the required Magento upgrade and deployment commands.

### Commands

```bash
php bin/magento maintenance:enable
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento setup:static-content:deploy -f
php bin/magento indexer:reindex
php bin/magento cache:flush
php bin/magento maintenance:disable
```

## 10. Test Frontend and Backend

Perform functional and regression testing.

Verify:
- Frontend pages
- Admin panel
- Customer registration and login
- Product listing and details
- Cart and checkout
- Payment methods
- Shipping methods
- Third-party integrations

## References

- [Adobe Commerce Upgrade Guide](https://experienceleague.adobe.com/en/docs/commerce-operations/upgrade-guide/overview)
- [Adobe Commerce System Requirements](https://experienceleague.adobe.com/en/docs/commerce-operations/installation-guide/system-requirements)
- [Adobe Commerce Release Notes](https://experienceleague.adobe.com/en/docs/commerce-operations/release/versions)
