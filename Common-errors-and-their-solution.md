# git rev-parse HEAD command fails

## Error Description

In the Controller/EasyBackupController.php attempts to execute the command `git rev-parse HEAD` in two places. Once for the status display and once to write the current Git header into the manifest.json. So that in the event of a recovery, the correct Kimai version can be determined with which the backup was created at the time.

In the UI the error looks like the following
![image](https://user-images.githubusercontent.com/3718449/191912919-ef7ee159-7c12-4024-bf60-311d802acbfe.png)

## Solution

Edit the Controller/EasyBackupController.php:
Remove the line 
```php
$manifest['git'] = str_replace(PHP_EOL, '', exec(self::CMD_GIT_HEAD));
```

Change the lines 
```php
$cmd = self::CMD_GIT_HEAD;
$status[$cmd] = exec($cmd);
``` 

to 

```php
$cmd = self::CMD_GIT_HEAD;
$status[$cmd] = '';
``` 

