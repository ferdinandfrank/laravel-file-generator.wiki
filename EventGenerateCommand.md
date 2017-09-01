Automatically generates event classes and their listeners as specified in the `EventServiceProvider` by using the [EventMake](https://github.com/ferdinandfrank/laravel-file-generator/wiki/EventMakeCommand) and the [ListenerMake](https://github.com/ferdinandfrank/laravel-file-generator/wiki/ListenerMakeCommand) commands.

### Usage
    php artisan event:generate [options]

### Options
| Option                         | Description                                                                        | Default      |
| ------------------------------ | ---------------------------------------------------------------------------------- | ------------ |
| -m, --models                   | Generate the event classes using the models corresponding to the event class names |              |
| -h, --help                     | Display a help message                                                             |              |
| -q, --quiet                    | Do not output any message                                                          |              |
| -V, --version                  | Display this application version                                                   |              |
|     --ansi                     | Force ANSI output                                                                  |              |
|    --no-ansi                   | Disable ANSI output                                                                |              |
| -n, --no-interaction           | Do not ask any interactive question                                                |              |
|     --env[=ENV]                | The environment the command should run under                                       |              |
| -v&#124;vv&#124;vvv, --verbose | Increase the verbosity of messages                                                 |              |
  