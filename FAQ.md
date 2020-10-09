- [How to Setting SSH port](#how-to-setting-ssh-port)

# How to Setting SSH port
 If you ssh port is not default `22`. You Can Set `ssh_config_params`
``` js
app.configure('production|development', function () {
    var env = app.get('env');
    if (env == 'production') {
        app.set('ssh_config_params', ['-p 59622']);  // <---  set ssh port
    }
}
```