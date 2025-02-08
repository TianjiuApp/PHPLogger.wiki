# 欢迎使用PHPLogger🎉
PHPLogger 是一个基于 PHP 的日志记录工具，它可以......
1. 将日志输出到终端或写入到文件，并且可以通过自定义日志的样式、格式和输出位置。
2. 在终端中，各个级别的日志都染上了相应的颜色。此外，你可以自定义每个级别的颜色。
3. 它提供了多种日志级别，方便你根据需要记录不同类型的信息。

下面，我将带你认识一些基本的Logger方法

## 1.returnLog方法

_调用此方法前需引用PHPLogger\Logger和PHPLogger\LoggerStyles类_

returnLog方法需要下面的参数：
```php
PHPLogger\Logger::returnLog(
    string
)
```

调用 `Logger::returnLog()` 方法可以输出指定级别的日志。例如：

```php
// 引入主类
use PHPLogger\Logger;
use PHPLogger\LoggerStyles;

Logger::returnLog('This is an info message','Main',LoggerStyles::Info->value);
Logger::returnLog('This is a warning message','Main',LoggerStyles::Warning->value);
Logger::returnLog('This is an error message','Main',LoggerStyles::Error->value);
```
终端将会输出：
```log
[2025-02-08 15:42:25][Main][Info] This is an info log
[2025-02-08 15:42:25][Main][Warning] This is a warning log
[2025-02-08 15:42:25][Main][Error] This is an error log
```
此外，PHPLogger提供了一些快捷方法，方便直接输出不同级别的日志：
```php
// 引入主类
use PHPLogger\Logger;

Logger::info('This is an info message','Main');
Logger::warning('This is a warning message','Main');
Logger::error('This is an error message','Main');
```
