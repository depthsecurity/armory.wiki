# Interactive Use

Armory comes with a helper file meant to be used with an interactive python interpreter, such as `ipython`.

To launch it, type:

`ipython -i shell.py`

This will load up the current ORM for the current database as well as provide a couple of helper functions.

# ORM

A Table object is already created for the following tables:

- Domains
- BaseDomains
- IPAddresses
- CIDRs
- Users
- Creds
- Vulns
- Ports
- Urls
- ScopeCIDRs

To get records from the database, use the .all() function. This will return a list of records that match that table.

```python
domains = Domains.all()
len(domains)
print(domains[0].domain)
```

