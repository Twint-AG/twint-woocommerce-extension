# TWINT Payment Plugin for WooCommerce

This plugin seamlessly integrates the TWINT payment gateway with your WooCommerce store, offering both **Regular** and **Express Checkout** options for a flexible, secure payment experience for your customers.

### Key Features

- **Regular Payment**: Customers can complete purchases using TWINT through the standard checkout process.
- **Express Checkout**: A faster checkout option designed to simplify and shorten the payment process for customers.

### Language Support

The module supports the following languages:

- English (en_US/en_GB)
- German (de_DE/de_CH)
- French (fr_FR/fr_CH)
- Italian (it_IT/it_CH)

### Requirements

- WordPress version 5.9 and up
- WooCommerce version 6.0.0 and up
- PHP version `>= 8.1`
- PHP `soap` extension
- A TWINT account

### PHP 8.1–8.3 and Composer security advisories

The TWINT SDK depends on the PHP Standard Library (PSL). One PSL vulnerability,
[GHSA-q8cp-xq93-r9jr](https://github.com/php-standard-library/php-standard-library/security/advisories/GHSA-q8cp-xq93-r9jr),
is published under two advisory IDs, because PSL was renamed:

| Package                                     | Advisory ID           | Used on      |
|---------------------------------------------|-----------------------|--------------|
| `azjezz/psl`                                | `PKSA-m8t6-hj2n-hhkz` | PHP 8.1, 8.2 |
| `php-standard-library/php-standard-library` | `PKSA-1pqq-yj5w-1wd4` | PHP 8.3      |

Every PSL release that supports PHP 8.1–8.3 is affected. The fix (PSL 6.4) requires PHP 8.4.

Composer 2.9 and later refuses to install affected packages, so on PHP 8.1–8.3
the installation fails with a message like "these were not loaded, because they
are affected by security advisories". On PHP 8.4 and later, nothing needs to be done.

The plugin archive ships with its dependencies already installed, so this only
affects you if you install the plugin or its dependencies with Composer.

This plugin and the TWINT SDK do not use the affected function (`Psl\Filesystem\create_temporary_file()`).
To install on PHP 8.1–8.3, allow both advisory IDs in your project before running
`composer require`:

```bash
composer config policy.advisories.ignore-id --json '["PKSA-m8t6-hj2n-hhkz","PKSA-1pqq-yj5w-1wd4"]'
```

On Composer 2.9 and 2.10, use `audit.ignore` instead of `policy.advisories.ignore-id`.

## Configuration

1. **Access TWINT Settings**:
   In your WordPress admin dashboard, select **TWINT** from the main sidebar menu.
2. **Set Up TWINT Credentials**:
   On the **TWINT Settings** page, upload your TWINT certificate file and enter the required account information, including API credentials, to complete the integration.

3. **Configure Payment Methods**:
   Go to the **TWINT Checkout** and **TWINT Express Checkout** sections to set up the available payment methods. You can customize settings such as payment flow and button placement for Express Checkout to fit your store’s needs.

4. **Save Changes**:
   After configuring the settings in each section, click **Save** to apply your changes.

## Usage

Once the plugin is installed and configured, TWINT will appear as a payment option at checkout. Customers can choose to pay using TWINT via the full **Regular Checkout** process or through the quicker **Express Checkout** button.

## Development

Local development runs entirely in Docker — no host PHP/Node required.

- **Local environment** — [`infra/local/README.md`](infra/local/README.md): two
  WordPress + WooCommerce instances (latest + minimum supported) with the plugin
  live-mounted and a CHF store + sample products provisioned automatically.
  Quickstart: `cd infra/local && cp .env.example .env && docker compose up -d --build`
  → http://localhost:8081 (and :8082).
- **Run CI locally** — [`infra/ci/README.md`](infra/ci/README.md): reproduce the
  GitLab `tests` (PHP 8.1–8.5) and `build-archive` jobs on your machine to verify
  a branch before pushing: `infra/ci/local-ci.sh all`.
- **Dependencies** — the repo ships per-PHP lockfiles (`composer81.lock` …
  `composer85.lock`). After changing `composer.json`, regenerate and commit them
  with `infra/local/bin/relock.sh`.

## Support

For any issues or feature requests, submit a GitHub issue or contact our support team at [plugin@twint.ch](mailto:plugin@twint.ch).

## License

This module is licensed under the [MIT License](https://opensource.org/licenses/MIT). For more details, see the [LICENSE](https://opensource.org/licenses/MIT) file.
