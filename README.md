# Dockerized Drupal Module Test Runner

This project provides a standalone `docker-compose.test.yml` designed to run Drupal PHPUnit tests (Unit and Kernel) for any module without requiring PHP, Composer, or a full Drupal stack installed locally.

## Features

- **Zero-Config**: Automatically detects the module name and version from your `composer.json`.
- **Isolated Environment**: Spins up a clean PHP 8.3 container, builds a temporary Drupal project, and runs your tests.
- **Dynamic Variables**: Easily switch Drupal versions or pass PHPUnit options via environment variables.
- **Standalone**: Works in any folder that contains a Drupal module's source code.

## Quick Start

### Simple Usage (Manual Copy)
1. Copy `docker-compose.test.yml` into your module's root directory.
2. Run the tests:
    ```bash
    docker-compose -f docker-compose.test.yml up --rm phpunit
    ```

### Alias

1. Save docker-compose.test.yml to a central location, like `~/.docker-drupal-test.yml`.
2. Add the following to your shell configuration:
    ```bash
    # Run Drupal tests from any directory
    alias dtest='docker-compose -f ~/bin/.docker-compose.test.yml run --rm phpunit'
    ```

## Usage

### Run tests
```bash
dtest
```

### Run tests with specific Drupal version
```bash
dtest -e DRUPAL_VERSION=^10.3
```

### Run tests with specific PHPUnit options
```bash
dtest -e PHPUNIT_OPTS="--testdox"
```

## Notes
- Clean up: Always use the --rm flag with docker-compose run or up to ensure the container is removed after the test completes.
- Missing Extensions: The script currently installs zip. If your module requires specific PHP extensions (like gd or sqlite), you may need to add them to the apt-get command inside the docker-compose.test.yml.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
