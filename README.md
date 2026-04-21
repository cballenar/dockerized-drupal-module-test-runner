# Dockerized Drupal Module Test Runner

This project provides a standalone `docker-compose.test.yml` that replicates the full Quality Assurance stack used in Drupal GitLab CI pipelines. It allows you to run **PHPUnit (including JS tests)**, **PHPCS**, **PHPStan**, and **Composer Validation** for any module without needing a local Drupal installation.

## Features

- **Full Stack**: Support for PHPUnit (Unit, Kernel, Functional & FunctionalJavascript), PHPCS (Drupal standards), PHPStan (Level 1+), and Composer validation.
- **Embedded Browser**: Automatically installs Chromium and Chromedriver to run JS-enabled tests.
- **Background Services**: Automatically launches a PHP web server and Chromedriver for functional testing.
- **Zero-Config**: Automatically detects the module name and version from your `composer.json`.
- **Isolated Environment**: Spins up a PHP 8.3 container and builds a temporary Drupal environment.
- **Dynamic Variable Toggles**: Easily enable/disable specific tools or switch Drupal versions via environment variables.

## Quick Start

### Simple: Copy and run
1. Copy `docker-compose.test.yml` into your module's root directory.
2. Run the full stack:
    ```bash
    docker-compose -f docker-compose.test.yml up --rm test-runner
    ```

### Recommended: Alias
Add this to your `.bashrc` or `.zshrc` to run the QA stack from any module directory:

1. Save docker-compose.test.yml to a central location.
2. Add the following to your shell configuration:
    ```bash
    # Run Drupal tests from any directory
    alias dqa='docker-compose -f ~/path/to/your/docker-compose.test.yml run --rm test-runner'
    ```

## Advanced Usage

### Toggle Specific Tools
By default, all checks run. You can disable them using environment variables:

```bash
# Run only PHPUnit
dqa -e RUN_PHPCS=false -e RUN_PHPSTAN=false -e RUN_COMPOSER_VALIDATE=false

# Run only PHPCS
dqa -e RUN_PHPUNIT=false -e RUN_PHPSTAN=false -e RUN_COMPOSER_VALIDATE=false
```

### Configuration Options
| Variable | Default | Description |
| --- | --- | --- |
| `DRUPAL_VERSION` | `^10.3` | The version of Drupal to test against. |
| `PHPUNIT_OPTS` | `--testdox` | Extra arguments for PHPUnit. |
| `PHPCS_STANDARD` | `Drupal,DrupalPractice` | Standards for PHPCS. |
| `PHPSTAN_LEVEL` | `1` | Analysis level for PHPStan. |

### Targeted PHPUnit execution
If you want to run a specific test class:
```bash
dqa -e PHPUNIT_OPTS="tests/src/Unit/MyTest.php"
```

## Notes
- **Clean up**: Always use the `--rm` flag with `docker-compose run` or `up` to ensure the container and its temporary volumes are removed after the test completes.
- **Wait Time**: The very first run takes 1–2 minutes to install system dependencies (Chromium, GD, etc.) and build the temporary Drupal project. Subsequent runs of the same container are much faster.

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
