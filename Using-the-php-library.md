* simple installation
* additional files in the project folder

### Dependencies

For ubuntu 14.x 16.x 18.x follow these steps:

First of all you need to install php repository with php 7.x :

1) Install add-apt-repository scripts and add repo
```shell
sudo apt-get update
sudo add-apt-repository -y ppa:ondrej/php
sudo apt-get update -y
```
Depends on your ubuntu version you should install python-software-properties (`sudo apt -y install python-software-properties`) or software-properties-common package (`sudo apt -y install software-properties-common`).

2) Install php-7.2 with needed mondules
```shell
sudo apt-get install php7.2-cli php7.2-curl php7.2-dev php7.2-gmp
```

3) Create a folder and unpack or clone this repository.

**For example (using git)**

```shall
cd ~
mkdir crypt_example_php
chmod 0777 crypt_example_php/
git clone https://github.com/metahashorg/crypt_example_php.git crypt_example_php/
```

4) Open the created folder and follow the steps below.

**For example**

```shall
cd ~/crypt_example_php/
```

5) Install `mdanter/ecc` library

a) Install composer

For ubuntu 14.x

```shell
curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer
```

For ubuntu 16.x 18.x

```shell
sudo apt-get install composer
```

b) Install mdanter/ecc with composer
```shell
composer require mdanter/ecc:0.5.0
```
**Note:** if you receive error like "The zip extension and unzip command are both missing, skipping." you need to install zip/unzip:
```shell
sudo apt install zip unzip
```

Sample output:
```shell
Using version 0.5.0 for mdanter/ecc
./composer.json has been created
Loading composer repositories with package information
Updating dependencies (including require-dev)
  - Installing fgrosse/phpasn1 (2.0.1)
    Downloading: 100%

  - Installing mdanter/ecc (v0.5.0)
    Downloading: 100%

fgrosse/phpasn1 suggests installing php-curl (For loading OID information from the web if they have not bee defined statically)

mdander/ecc will be install in vendor/ folder in current directory
```

6) Create the folder `data` and set Read and Write permissions (unix chmod 0777)

**For example**

```shell
mkdir data
chmod 0777 data/
```