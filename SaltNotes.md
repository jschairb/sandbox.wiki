Notes, hints, allegations of using Salt.

## Commands

### Bootstrapping

See [saltstack/saltbootstrap](https://github.com/saltstack/salt-bootstrap) for more information.

* `curl -L http://bootstrap.saltstack.org | sh -s -- -M git v0.17.0`
* `curl -L http://bootstrap.saltstack.org | sh -s -- -h`

### Running It All

* `salt '*' state.highstate`

### Starting and Stopping

This is for Ubuntu. See [directions](http://docs.saltstack.com/topics/tutorials/walkthrough.html#setting-up-the-salt-master).

* `service salt-master start`
* `service salt-minion start`

### Viewing Pillar Items

* `salt '*' pillar.items`

## Idioms

### Restart service when file changes

```yaml
salt-minion:
  service:
    - running
    - watch:
      - file: /etc/salt/minion
```

### Getting pillar data

Use `salt['pillar.get']('key1:key2:key3', 'default_value')` to dive into multi-level dicts.

```text
{{ salt['pillar.get']('salt-master:host', 'master') }}
```

