Creates a new Eloquent model class.

### Usage
    php artisan make:model [options] [--] <name>

### Arguments
| Argument  | Description               | Note     |
| --------- | ------------------------- | -------- |
| name      | The name of the class     | Required |

### Options
| Option                         | Description                                                           | Default   |
| ------------------------------ | --------------------------------------------------------------------- | --------- |
| -m, --migration                | Create a new migration file for the model                             |           |
|  -c, --controller              | Create a new controller for the model                                 |           |
|  -r, --resource                | Indicates if the generated controller should be a resource controller |           |
| -h, --help                     | Display a help message                                                |           |
| -q, --quiet                    | Do not output any message                                             |           |
| -V, --version                  | Display this application version                                      |           |
|     --ansi                     | Force ANSI output                                                     |           |
|    --no-ansi                   | Disable ANSI output                                                   |           |
| -n, --no-interaction           | Do not ask any interactive question                                   |           |
|     --env[=ENV]                | The environment the command should run under                          |           |
| -v&#124;vv&#124;vvv, --verbose | Increase the verbosity of messages                                    |           |

### Stubs
This table gives you an overview when which stub file is used as a template to create the php file.

| Stub                      | Command Restriction                                        |         
| ------------------------- | ---------------------------------------------------------- |
| model.stub                | Always used                                                |

