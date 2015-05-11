Let assume that we have this inventory:

```yml
groups:
  - myhost.example.com
```

To assign a inventory group variable to the automatically created tag group `example` type:

```yml
tagvars:
  example:
    foo: 1
```

