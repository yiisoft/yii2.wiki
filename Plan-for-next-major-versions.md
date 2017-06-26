These are thoughts additional to [open issues](https://github.com/yiisoft/yii2/milestones/2.1.x) about good to have in Yii 2.1 things.

# 2.1

## Infrastructure

- [x] Switch to 2.1.x.x SemVer release tagging.
- [ ] Soft-deprecate 2.0 after releasing 2.1 (no new features, bugfixes only).
- [ ] Announce LTS.

## Requirements

- [ ] [Raise requirements to PHP 7.1](https://github.com/yiisoft/yii2/issues/11397).
- [ ] Drop HHVM support.

## Cleanup

- [ ] Remove everything marked as `@deprecated`.
- [ ] Use `password_hash()` instead of Security methods for passwords.
- [ ] See if more PHP 7.1 features could be used and more compatibility hacks removed.
- [ ] [Error handler](https://github.com/yiisoft/yii2/issues/14348).

## Client side

- [ ] [Re-write Gii JavaScript not to use jQuery](https://github.com/yiisoft/yii2-gii/issues/282).
- [ ] [Re-write Debug JavaScript not to use jQuery](https://github.com/yiisoft/yii2-debug/issues/246).
- [ ] Make core jQuery-free.
- [ ] [Move `MaskedInput` into separate repository](https://github.com/yiisoft/yii2-maskedinput).
- [x] Make fxp composer plugin optional. Describe how to use asset packagist instead.
- [ ] Remove dependencies on any clientside libraries.
- [ ] Extract PJAX into extension.

## Security

- [ ] Remove custom random number generation in favor of what's in PHP 7.
- [ ] Remove custom bcrypt password hashing in favor of what's in PHP 7.

## Databases

- [ ] Implement `change()` for migrations.
- [ ] Move MSSQL into extension.
- [ ] Move Oracle into extension.
- [ ] Remove Cubrid support.
- [ ] Implement upsert.
- [ ] Implement batch w/ ignore.

## Logging

- [ ] Separate profiling and logging.
- [ ] Check if we can drop our own logging in favor of Monolog.

## Request

- [ ] Add `$request->getFile($name)` that returns `UploadedFile` instance.

## Features

- [ ] Introduce configuration manager.

## App templates

- [ ] Implement API template.
- [ ] Implement more sophisticated basic template.
- [ ] Drop advanced template?

# 2.2

- [ ] Consider introducing PHP 7 strict scalar types everywhere.
- [ ] Decouple routing from controllers and modules. Allow specifying any class method as a callback for a matching route.

# Random ideas

## Core

- Merge `components` and DI container configs.
- More interfaces, stricter type hinting.
- See if it's possible to use [SuperClosure](https://github.com/jeremeamia/super_closure) to simplify serialization code / solve quirks.
- Keep behaviors. It's not possible to attach traits runtime.
- [finalize classes where possible](https://ocramius.github.io/blog/when-to-declare-classes-final/).
- When triggering events, pass data as a separate argument instead of a part of event object (commonly referred to as inconvenient).
- Extract `findIdentityByAccessToken` from `IdentityInterface` (looks weird when it's not implemented in all web apps).
- Try to eliminate `Object` and `Component` turning these into traits. Could extract AccessorTrait, EventTrait etc. Alternatively we can drop accessors. Will get [PSR-2](https://github.com/yiisoft/yii2/issues/11956) and stricter interfaces in exchange additionally to possibility to get more performance.

## Web

Consider PSR-7 compatible middleware.

## Application templates

- Get rid of init script. It's not really matches what most people are expecting from it.

## Models

- Avoid rule duplication in model/form model.
- Use HTML-5 data attributes to specify validation rules + global validation script that doesn't require additional config.

## Globals

- Move methods from Yii class into helpers. For example, `Yii::getAlias()` could be `FileHelper::getAlias()`.

## Environments

- Use [dotenv](https://github.com/vlucas/phpdotenv) or alike approach.
- Adjust YII_ENV and other environment related stuff in framework core.

## Translations

- Use `_` instead of `-`. Or other way around for view files, message files etc.

## Bootstrap extension

- Remove all widgets that doing things that could be done simpler via plain HTML.

## Decoupling

Consider decoupling components from framework making them general purpose PHP ones where it makes sense.

## Cache

- https://stackoverflow.com/questions/34008096/why-yii2-uses-abbreviated-methods-names-in-yii-caching-cache/34015634
- Consider PSR cache.

# Candidates for core-independent general PHP packages

- Cache
- Migrations
- Events?
- Captcha
- Console
- i18n
- log
- mutex
- RBAC