# Documentation Tool:
## phpDocumentor Installation Guide

Follow the official installation guide below.

### Official Website

- https://www.phpdoc.org/

### Installation Using Composer

```bash
composer require --dev phpdocumentor/phpdocumentor
```

### Verify Installation

```bash
phpdoc --version
```
### Generate Documentation

Generate HTML documentation from your PHP source code.

```bash
phpdoc -d src -t docs
```

### Parameters

| Parameter | Description |
|-----------|-------------|
| `src` | PHP source code directory |
| `docs` | Output directory for generated HTML documentation |


### View the Documentation

After the documentation is generated, open:

```text
docs/index.html
```
## Source Code Documentation Example:
### PHP Source Code
<img width="894" height="680" alt="Screenshot 2026-07-25 175846" src="https://github.com/user-attachments/assets/4f1d4ef2-fb59-49d9-ba05-5d34f0360cac" />
