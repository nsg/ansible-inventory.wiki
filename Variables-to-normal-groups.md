Normal group variables are defined inline like this:

```yml
groups:
  site:
    docker:
      - dockerhost1.example.com
    vars:
      foo: 2
  vars:
    foo: 1
```

The variable `foo` is set to `1` to the group `site`, and `2` to `docker`. The variable will be `2` on the host `dockerhost1` because normal groups are hierarchical.