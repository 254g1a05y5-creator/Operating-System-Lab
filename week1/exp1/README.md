 # OSLAB-5Y5
It is an operating system lab
# Experiment 1(a): Practicing Basic UNIX Commands

## Aim
To practice basic UNIX commands.

## 1. GENERAL COMMANDS

```bash
# 1. Display current date and time
date
```

# Output:
![Date](images/date.png)

```bash
# 2. Display date only
date +%D
```
# Output:
![Date](images/date.png.png)

```bash
# 3. Display time only
date +%T
```

# Output:
![Time](images/date%t.png.png)

```bash
# 4. Display year
date +%Y
```

# Output:
![Year](images/date%y.png.png)

```bash
# 5. Display hour
date +%H
```

# Output:
![Hour](images/date%h.png.png)

```bash
# 6. Display current month calendar
cal
```

# Output:
![Calendar](images/cal.png.png)

```bash
# 7. Display calendar of a year
cal 2026
```

# Output:
![Year Calendar](images/calyear.png.png)

```bash
# 8. Display calendar of a specific month and year
cal 12 2026
```
```bash
# 9. Display all logged-in users
who
```

# Output:
![Who](images/who.png.png)

```bash
# 10. Display current user details
who am i
```

# Output:
![Who Am I](images/whoami.png.png)

```bash
# 11. Display terminal name
tty
```
# Output:
![TTY](images/tty.png.png)

```bash
# 12. Display operating system
uname
```

# Output:
![Uname](images/uname.png.png)

```bash
# 13. Display kernel version
uname -r
```

# Output:
![Kernel Version](images/uname-r.png.png)

```bash
# 14. Display node name
uname -n
```

# Output:
![Node Name](images/uname -n.png.png)

```bash
# 15. Display given text
echo "Hello World"
```

# Output:
![Echo](images/echo.png.png)

```bash
# 16. Display home directory
echo $HOME
```

# Output:
![Home](images/echo$.png.png)

```bash
# 17. Basic calculator
bc
```

# Output:
![Calculator](images/bc.png.png)

```bash
# 18. Print a file
lp file1
```
```bash
# 19. Display manual of a command
man ls
```

# Output:
![Manual](images/manls.png.png)

```bash
# 20. Display command history
history
```

# Output:
![History](images/history.png.png)

```bash
# 21. Exit
exit
```

# Output:
![Exit](images/exit.png.png)
```

## 2. DIRECTORY COMMANDS

```bash
# 22. Display present working directory
pwd
```

# Output:
![PWD](images/pwd.png.png)

```bash
# 23. Create a directory
mkdir dir
```

# Output:
![Mkdir](images/mkdir1.png.png)

```bash
# 24. Create multiple directories
mkdir dir1 dir2
```

# Output:
![Multiple Directories](images/mkdir2.png.png)

```bash
# 25. Change directory
cd subdir
```
```bash
# 26. Switch to home directory
cd
```

# Output:
![Home Directory](images/cd.png.png)

```bash
# 27. Switch to root directory
cd /
```

# Output:
![Root Directory](images/cd-slash/png.png)

```bash
# 28. Move to parent directory
cd ..
```

# Output:
![Parent Directory](images/cd(..).png.png)

```bash
# 29. Remove empty directory
rmdir subdir
```
```bash
## 3. FILE COMMANDS

```bash
# 30. Create a file with contents
cat > file1
```

# Output:
![Create File](images/cat-1.png.png)

```bash
# 31. Display file contents
cat file1
```

# Output:
![Display File](images/cat-2.png.png)

```bash
# 32. Append contents to a file
cat >> file1
```

# Output:
![Append File](images/cat-3.png.png)

```bash
# 33. Copy a file
cp file1 file2
```
# Output:
![Copy File](images/src.png.png)
```bash
# 34. Copy with confirmation
cp -i file1 file2
```
# Output:
![Copy File](images/cp -i.png.png)

```bash
# 35. Copy directory recursively
cp -r dir1 dir2
```
# Output:
![Copy File](images/cp-r.png.png)
```bash
# 36. Rename a file
mv file1 file2
```
# Output:
![Rename File](images/mv.png.png)
```bash
# 37. Move multiple files to a directory
mv f1 f2 f3 dir
```
```bash
# 38. Remove a file
rm file1
```
# Output:
![Remove File](images/rm-1.png.png)
```bash
# 39. Remove all non-hidden files
rm *
```
```bash
# 40. Remove files and directories recursively
rm -r *
```
# Output:
![Remove File](images/rm-3.png.png)
```bash
# 41. List files and directories
ls
```
# Output:
![List File](images/ls-1.png.png)
```bash
# 42. Check a file or directory
ls file1
```
# Output:
![List File](images/ls-2.png.png)
```bash
# 43. List files matching a pattern
ls name*
```
```bash
# 44. List hidden files
ls -a
```
# Output:
![List File](images/ls-4.png.png)
```bash
# 45. List directory contents in columns
ls -x dir
```

```bash
# 46. Recursive listing
ls -R
```
```bash
# 47. Long listing
ls -l
```
# Output:
![Long File](images/ls-7.png.png)
```bash
# 48. Compare two files
cmp file1 file2
```
# Output:
![Compare File](images/cmp.png.png)
```bash
# 49. Count lines, words and bytes
wc file1
```
```bash
# 50. Change file permissions
chmod 740 file1
```
## Result
Thus, the basic UNIX commands were practiced and their outputs were verified successfully.