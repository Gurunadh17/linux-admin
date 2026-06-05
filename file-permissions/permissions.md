# File Permissions

## Objective

Learn how Linux file permissions work.

## Commands Performed

### Create Directory

```bash
mkdir project
```

### Check Permissions

```bash
ls -ld project
```

Output:

```text
drwxr-xr-x. 2 root root 6 Jun 5 09:36 project
```

### Change Permissions

```bash
chmod 755 project
```

### Verify Permissions

```bash
ls -ld project
```

Output:

```text
drwxr-xr-x. 2 root root 6 Jun 5 09:36 project
```

## Permission Breakdown

755 means:

* Owner = 7 = rwx
* Group = 5 = r-x
* Others = 5 = r-x

Permission Table:

| Value | Permission |
| ----- | ---------- |
| 7     | rwx        |
| 6     | rw-        |
| 5     | r-x        |
| 4     | r--        |

## Learning Outcome

* Learned how to view permissions using ls -l
* Learned how to change permissions using chmod
* Understood the meaning of 755 permissions

