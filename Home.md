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
$ ./inventory.py --list
{
  "com": {
    "hosts": [
      "myhost01.example.com"
    ]
  }, 
  "myhost": {
    "hosts": [
      "myhost01.example.com"
    ]
  }, 
  "root": {
    "hosts": [
      "myhost01.example.com"
    ]
  }, 
  "_meta": {
    "hostvars": {}
  }, 
  "example": {
    "hosts": [
      "myhost01.example.com"
    ]
  }
}
```