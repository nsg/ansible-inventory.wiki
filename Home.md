All you need is `inventory.py` from this repository. I recommend that you check it in with your inventory files to keep things simple. The script will try to open a file called `inventory.yml` from your current directory by default.

A simple test yaml-inventory looks like this:
```
$ cat inventory.yml
---

groups:
  - myhost01.example.com
```

Run the script and inspect the output:
```
$ ansible -i inventory.py --list-hosts -m setup all
    myhost01.example.com
```

For more information see the sub pages.