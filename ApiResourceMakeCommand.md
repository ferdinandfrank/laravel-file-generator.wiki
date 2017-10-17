Creates a new API resource.

**Note:** This command is equal to Laravel's native command `php artisan make:resource`

### Usage
    php artisan make:api-resource [options] [--] <name>
### Arguments
| Argument  | Description             | Note     |
| --------- | ----------------------- | -------- |
| name      | The name of the class   | Required |

### Options
| Option                         | Description                                   | Default      |
| ------------------------------ | --------------------------------------------- | ------------ |
| -c, --collection               | Create a resource collection                  |              |
| -h, --help                     | Display a help message                        |              |
| -q, --quiet                    | Do not output any message                     |              |
| -V, --version                  | Display this application version              |              |
|     --ansi                     | Force ANSI output                             |              |
|    --no-ansi                   | Disable ANSI output                           |              |
| -n, --no-interaction           | Do not ask any interactive question           |              |
|     --env[=ENV]                | The environment the command should run under  |              |
| -v&#124;vv&#124;vvv, --verbose | Increase the verbosity of messages            |              |

### Stubs
This table gives you an overview when which stub file is used as a template to create the php file.

| Stub                         | Command Restriction                                        |         
| ---------------------------- | ---------------------------------------------------------- |
| api-resource-collection.stub | Used when option `-c, --collection` is provided            |
| api-resource.stub            | Used when none of the above options is provided            |