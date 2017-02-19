Creates a new controller class, model class, policy class and a request class for the specified name. Also creates an entry for the resource routes to the controller methods in the application's `web.php` routes file (as specified in the config file).

### Usage
    php artisan make:resource <name>

### Arguments
| Argument  | Description                                                                      | Note     |
| --------- | -------------------------------------------------------------------------------- | -------- |
| name      | The full name of the model (including the namespace) to generate the classes for | Required |

### Options
| Option                         | Description                                            | Default      |
| ------------------------------ | ------------------------------------------------------ | ------------ |
| -h, --help                     | Display a help message                                 |              |
| -q, --quiet                    | Do not output any message                              |              |
| -V, --version                  | Display this application version                       |              |
|     --ansi                     | Force ANSI output                                      |              |
|    --no-ansi                   | Disable ANSI output                                    |              |
| -n, --no-interaction           | Do not ask any interactive question                    |              |
|     --env[=ENV]                | The environment the command should run under           |              |
| -v&#124;vv&#124;vvv, --verbose | Increase the verbosity of messages                     |              |

### Stubs
This table gives you an overview when which stub file is used as a template to create the php file.

| Stub                      | Command Restriction                                        |         
| ------------------------- | ---------------------------------------------------------- |
| resource.stub             | Always used                                                |
