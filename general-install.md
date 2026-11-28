# Installation

#### Windows

1. Install the Microsoft Visual C++ Redistributable for Visual Studio 2019 if it is not already installed.
2. Install [NGC-UTILITIES](https://github.com/AbyssMorgan/NGC-TOOLKIT/releases) once.
3. Install [NGC-TOOLKIT](https://github.com/AbyssMorgan/NGC-TOOLKIT/releases)
4. Download and run ``NGC-VOLUME-MANAGER-v?.?.?-PHP-?.?.ngcp``

#### Linux

1. Install PHP for you distribution
2. Download ``NGC-VOLUME-MANAGER-v?.?.?-PHP-?.?.ngcp``
3. Add executable permission via chmod +x ``NGC-VOLUME-MANAGER-v?.?.?-PHP-?.?.ngcp``
4. Run ``NGC-VOLUME-MANAGER-v?.?.?-PHP-?.?.ngcp``

This guide describes the installation of PHP 8.6 CLI with the following extensions:

- `php8.6-cli`
- `php8.6-mbstring`
- `php8.6-readline`
- `php8.6-curl`
- `php8.6-sqlite3`
- `php8.6-fileinfo`

> **Note:** Package names vary by distribution. Some extensions, such as `fileinfo` and `readline`, are included in other packages and do not require a separate package installation.

---

## 1. Debian 12 / Debian 13

PHP 8.6 availability in Debian repositories depends on the distribution version. You can use the PHP repository maintained by Ondřej Surý.

### Add the PHP repository

```bash
sudo apt update

sudo apt install -y \
    ca-certificates \
    curl \
    lsb-release

sudo curl -sSLo /tmp/debsuryorg-archive-keyring.deb \
    https://packages.sury.org/debsuryorg-archive-keyring.deb

sudo dpkg -i /tmp/debsuryorg-archive-keyring.deb

echo "deb [signed-by=/usr/share/keyrings/deb.sury.org-php.gpg] https://packages.sury.org/php/ $(lsb_release -sc) main" \
    | sudo tee /etc/apt/sources.list.d/php.list

sudo apt update
```

### Install PHP 8.6

```bash
sudo apt install -y \
    php8.6-cli \
    php8.6-common \
    php8.6-mbstring \
    php8.6-readline \
    php8.6-curl \
    php8.6-sqlite3
```

The `fileinfo` extension is included in `php8.6-common`.

---

## 2. Ubuntu 22.04 / 24.04 / 26.04

For Ubuntu, the easiest solution is Ondřej Surý's PPA repository, for versions where it is available.

### Add the PHP repository

```bash
sudo apt update

sudo apt install -y software-properties-common

sudo add-apt-repository -y ppa:ondrej/php

sudo apt update
```

If the PPA does not yet provide packages for a particular Ubuntu version, check package availability in the `packages.sury.org` repository.

### Install PHP 8.6

```bash
sudo apt install -y \
    php8.6-cli \
    php8.6-common \
    php8.6-mbstring \
    php8.6-readline \
    php8.6-curl \
    php8.6-sqlite3
```

The `fileinfo` extension is included in `php8.6-common`.

---

## 3. Fedora 44 / Fedora 45

PHP 8.6 is available in the official repositories of current Fedora releases.

### Installation

```bash
sudo dnf install -y \
    php-cli \
    php-common \
    php-mbstring \
    php-curl \
    php-sqlite3
```

Mapping of the required packages:

| Requirement | Fedora package |
|---|---|
| php8.6-cli | php-cli |
| php8.6-mbstring | php-mbstring |
| php8.6-readline | php-cli |
| php8.6-curl | php-curl |
| php8.6-sqlite3 | php-sqlite3 |
| php8.6-fileinfo | php-common |

You can check the PHP version if needed:

```bash
php -v
```

---

## 4. Rocky Linux / AlmaLinux / RHEL 8, 9 and 10

For Enterprise Linux distributions, using the Remi repository is recommended.

### Install repositories

Example for Rocky Linux and AlmaLinux 9:

```bash
sudo dnf install -y epel-release

sudo dnf install -y \
    https://rpms.remirepo.net/enterprise/remi-release-9.rpm

sudo dnf config-manager --set-enabled crb
```

For other versions, change the repository release number appropriately:

- EL 8 – `remi-release-8.rpm`
- EL 9 – `remi-release-9.rpm`
- EL 10 – `remi-release-10.rpm`

On RHEL, enable the appropriate CodeReady Builder repository instead of `crb`.

### Enable PHP 8.6

For systems using DNF 4:

```bash
sudo dnf module reset php -y

sudo dnf module switch-to php:remi-8.6/common -y
```

Fedora using DNF 5 requires a different module configuration procedure.

### Install the required extensions

```bash
sudo dnf install -y \
    php-cli \
    php-common \
    php-mbstring \
    php-curl \
    php-sqlite3
```

`readline` is provided by the CLI package, while `fileinfo` is provided by `php-common`.

---

## 5. Arch Linux / Manjaro

PHP 8.6 is available in Arch Linux's official Extra repository.

### Installation

```bash
sudo pacman -Syu

sudo pacman -S --needed php
```

The `php` package includes the CLI interpreter and standard extensions, including:

- mbstring
- readline
- curl
- sqlite3
- fileinfo

There is no need to install a separate package for every extension.

### Verification

```bash
php -v

php -m
```

> Arch Linux is a rolling-release distribution. The PHP version in the official repository may change with updates.

---

## 6. Installation verification

After installation, check the interpreter version regardless of the distribution:

```bash
php -v
```

The expected result should indicate PHP 8.6.x.

### Check the required extensions

```bash
php -m
```

You can also check all required extensions with one command:

```bash
php -r '
$extensions = [
    "mbstring",
    "readline",
    "curl",
    "sqlite3",
    "fileinfo"
];

foreach ($extensions as $extension) {
    printf(
        "%-12s %s\n",
        $extension,
        extension_loaded($extension) ? "OK" : "MISSING"
    );
}
'
```

Expected result:

```text
mbstring     OK
readline     OK
curl         OK
sqlite3      OK
fileinfo     OK
```

### Check SQLite availability

```bash
php -r '
var_dump(extension_loaded("sqlite3"));
var_dump(class_exists("SQLite3"));
'
```

Expected result:

```text
bool(true)
bool(true)
```

---

## 7. Summary

| Distribution | Package manager | PHP package |
|---|---|---|
| Debian | APT | php8.6-cli |
| Ubuntu | APT | php8.6-cli |
| Fedora | DNF | php-cli |
| Rocky Linux | DNF | php-cli |
| AlmaLinux | DNF | php-cli |
| RHEL | DNF | php-cli |
| Arch Linux | Pacman | php |
| Manjaro | Pacman | php |

**Important:** In RPM-based and Arch Linux distributions, package names do not include the PHP version number. Before installing, ensure that the enabled repositories provide PHP 8.6.