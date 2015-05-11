It is important that you understand the difference between tag groups and normal groups and how they are assigned.

## Normal groups

These are simple in the sense that they works exactly like normal Ansible groups like `[group]` and so on. Let me explain with a example.

```ini
[mygroup:children]
subgroup1
subgroup2

[subgroup1]
myhost1.example.com
myhost2.example.com

[subgroup2]
myhost3.example.com
```

To define the same thing in YAML use something like this:
```yml
---

groups:
  subgroup1:
    - myhost1.example.com
    - myhost2.example.com
  subgroup1:
    - myhost3.example.com
```

## Automatic tag groups

The example above actually creates tree more groups, the group `myhost`, `example` and `com`. Basically the host and domain name is split on `[^[0-9a-z]]`.