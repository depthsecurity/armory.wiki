# Configuring Armory

Armory makes use of `.ini` files located in `config/` for setting default options for various commands, as well as configuring Armory itself.

# settings.ini

The file `config/settings.ini` contains the base configuration for Armory. For convenience, a file `settings.ini.sample` is included. The contents are as follows:

```
[PROJECT]
# This is the base path of the project. All generated data as well
# as the database will be stored in here. Ideally, you change this
# path with each new project.
base_path = /home/user/path

# This is the path for custom reports and modules that aren't
# necessarily synced up with git. This is for stuff that doesn't
# really make sense for anyone else to use except you (or your
# company)
# custom_reports = /opt/custom/reports
# custom_modules = /opt/custom/modules

[DATABASE]
backend = sqlite3

# Used for sqlite3 - name of file
filename = database.sqlite3

# Used for MySQL
username = user
password = password
server = server
host = host
```

The [PROJECT] section contains specific settings for various projects. It is recommended to use a unique `base_path` for each assessment you are doing. By default (and with a couple exceptions (*cough* aquatone *cough*) all output is stored under the base_path. This allows you to keep all of the data of the assessment in one place.

The [DATABASE] section has options for configuring the database. At this time, Armory has only been tested with sqlite3, but since the backend is SQLAlchemy other databases should work.

## Module configuration

Any module can have configuration options specified in `<module_name>.ini`. For example, 