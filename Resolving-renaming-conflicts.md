F2 tries to prevent common renaming problems by analysing the target
destinations for conflicts and other potential problems.

## Common renaming problems

The following problems are detected automatically for each renaming operation:

- When two files are renamed to the same name.
- When the new name of a file contains forbidden characters (varies depending on
  the OS).
- When a file is renamed to the name of an existing file.
- When the name of a file maximum allowed length (255 characters in Windows, and
  255 bytes on Unix).
- When the target destination contains trailing periods (Windows only).
- When the new filename is empty.

If any of the above problems are detected, the renaming operation fails and all
the problematic files are listed out for inspection. The renaming operation
cannot proceed unless the errors are fixed.

### Examples

1. Renaming two files to the same path:

   ```bash
   f2 -f "Screenshot from (.*)\.png" -r '{<$1>.dt.YYYY}/{<$1>.dt.MMMM}/Screenshot{ext}'
   ```

   ```text
   ┌──────────────────────────────────────────────────────────────────────────────────────────────────────┐
   | ORIGINAL                                | RENAMED                   | STATUS                         |
   | **************************************************************************************************** |
   | Screenshot from 2022-04-12 14:37:35.png | 2022/April/Screenshot.png | overwriting newly renamed path |
   | Screenshot from 2022-04-12 15:58:55.png | 2022/April/Screenshot.png | overwriting newly renamed path |
   └──────────────────────────────────────────────────────────────────────────────────────────────────────┘
   ```

2. Renaming to an empty filename

   ```bash
   f2 -f "Screenshot from (.*)\.png"
   ```

   ```text
   ┌────────────────────────────────────────────────────────────────────┐
   | ORIGINAL                                | RENAMED | STATUS         |
   | ****************************************************************** |
   | Screenshot from 2022-04-12 14:37:35.png |         | empty filename |
   | Screenshot from 2022-04-12 15:58:55.png |         | empty filename |
   | Screenshot from 2022-06-03 11:29:16.png |         | empty filename |
   | Screenshot from 2022-09-26 21:19:15.png |         | empty filename |
   └────────────────────────────────────────────────────────────────────┘
   ```

## Fixing conflicts automatically

Fixing each problem manually can be tedious and time consuming, so F2 provides a
way to automatically fix all conflicts at once! You should include the
`--fix-conflicts` or `-F` flag in the renaming conflict.

Here's how F2 fixes each type of conflict:

#### 1. Target already exists on the filesystem

```bash
f2 -f 'a' -r 'b'
```

```text
┌──────────────────────────────────────────┐
| ORIGINAL | RENAMED | STATUS              |
| **************************************** |
| a.txt    | b.txt   | path already exists |
└──────────────────────────────────────────┘
```

This conflict is automatically fixed by adding a number suffix to the target
destination to differentiate it from the existing one.

```bash
f2 -f "a" -r "b" -F
```

```text
┌───────────────────────────────┐
| ORIGINAL | RENAMED   | STATUS |
| ***************************** |
| a.txt    | b (2).txt | ok     |
└───────────────────────────────┘
```

#### 2. Two or more files are renamed to the same target

```bash
f2 -f 'a|b' -r 'c'
```

```text
┌─────────────────────────────────────────────────────┐
| ORIGINAL | RENAMED | STATUS                         |
| *************************************************** |
| a.txt    | c.txt   | overwriting newly renamed path |
| b.txt    | c.txt   | overwriting newly renamed path |
└─────────────────────────────────────────────────────┘
```

This conflict is automatically resolved by an incrementing number suffix
(staring at 2) to all target names except the first one to differentiate them
accordingly.

```bash
f2 -f 'a|b' -r 'c' -F
```

```text
┌───────────────────────────────┐
| ORIGINAL | RENAMED   | STATUS |
| ***************************** |
| a.txt    | c.txt     | ok     |
| b.txt    | c (2).txt | ok     |
└───────────────────────────────┘
```

#### 3. Empty filename

```bash
f2 -f 'a.txt' # replacement will be an empty string if omitted
```

```text
┌─────────────────────────────────────┐
| ORIGINAL | RENAMED | STATUS         |
| *********************************** |
| a.txt    |         | empty filename |
└─────────────────────────────────────┘
```

This conflict is automatically fixed by by leaving the file name unchanged.

```bash
f2 -f 'a.txt' -F
```

```command
┌────────────────────────────────┐
| ORIGINAL | RENAMED | STATUS    |
| ****************************** |
| a.txt    | a.txt   | unchanged |
└────────────────────────────────┘
```

#### 4. Target path contains invalid characters

```bash
f2 -f 'a' -r 'c:'
```

```text
┌──────────────────────────────────────────────────────┐
| ORIGINAL | RENAMED | STATUS                          |
| **************************************************** |
| a.txt    | c:.txt  | invalid characters present: (:) |
└──────────────────────────────────────────────────────┘
```

The conflict is automatically fixed by removing all the offending characters
from the target path.

```bash
f2 -f 'a' -r 'c:' -F
```

```text
┌─────────────────────────────┐
| ORIGINAL | RENAMED | STATUS |
| *************************** |
| a.txt    | c.txt   | ok     |
└─────────────────────────────┘
```

#### 5. Target path contains trailing periods (Windows only)

Windows does not allow trailing periods in a file name or directory name so they
are auto detected as problems:

```bash
f2 -f 'a' -r 'new../a'
```

```text
┌──────────────────────────────────────────────────────────┐
| ORIGINAL | RENAMED     | STATUS                          |
| ******************************************************** |
| a.txt    | new../a.txt | trailing periods are prohibited |
└──────────────────────────────────────────────────────────┘
```

This conflict is automatically fixed by removing the trailing periods.

```bash
f2 -f 'a' -r 'new../a' -F
```

```text
┌───────────────────────────────┐
| ORIGINAL | RENAMED   | STATUS |
| ***************************** |
| a.txt    | new/a.txt | ok     |
└───────────────────────────────┘
```

#### 6. Target path exceeds maximum allowed length

This conflict is automatically fixed by stripping characters from the end of the
destination path until its length no longer exceeds the maximum allowed number.
