# Magento 2 Upgrade

## Upgrade Checklist

| Step | Task | Notes |
|:---:|---|---|
| 1 | Take database backup | Take a full database backup. |
| 2 | Take code backup | Include `app`, `composer.json`, `composer.lock`, configuration and custom modules. |
| 3 | List installed patches | Record Adobe Quality Patches and isolated security patches. |
| 4 | Check current environment | Verify PHP, Composer, MariaDB, OpenSearch and RabbitMQ versions. |
| 5 | Update Docker stack | Update PHP and other required services. |
| 6 | Update composer.json | Set the target Magento version and compatible dependencies. |
| 7 | Run Composer update | Update dependencies and generate `composer.lock`. |
| 8 | Review installed patches | Check patch compatibility with the target Magento version. |
| 9 | Run Magento commands | Run upgrade, compile, static content deployment, reindex and cache commands. |
| 10 | Test frontend and backend | Perform functional and regression testing. |

## References

- [Adobe Commerce Upgrade Guide](https://experienceleague.adobe.com/en/docs/commerce-operations/upgrade-guide/overview)
- [Adobe Commerce System Requirements](https://experienceleague.adobe.com/en/docs/commerce-operations/installation-guide/system-requirements)
- [Adobe Commerce Release Notes](https://experienceleague.adobe.com/en/docs/commerce-operations/release/versions)
