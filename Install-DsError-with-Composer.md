## Instruction

1. Download [Composer](https://getcomposer.org/download/) if not already installed
2. Go to your project directory

> $ Cd current_project

3. execute composer require dsblack/dserror
```
$ composer require dsblack/dserror
#Output:
  Info from https://repo.packagist.org: #StandWithUkraine
  Using version dev-main for dsblack/dserror
  ./composer.json has been updated
  Running composer update dsblack/dserror
  Loading composer repositories with package information
```

4. Ready, you would already have DsError, the structure within your project would be:

```mermaid
graph TD;
A[dsblack]-->B[scr];
B-->C[Dictionaries];
B-->D[DescriptionError];
C-->E[PayPal];;
C-->F[Stripe];
E-->G[Files Lenguages];
```