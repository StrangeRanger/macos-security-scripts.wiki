# Introduction

`root-disabler.sh` disables the root account. This prevents users from being able to log into root via `su`. Note that it doesn't prevent users from becoming root via methods such as `sudo su`.

Example output:

```txt
We will now disable the root account. Press [Enter] to continue.
username = hunter
user password:

dsenableroot:: ***Successfully disabled root user.
```

## Change Log

### v1.0.1 - 2020-09-20

#### Changed

* Renamed file

<hr>

### v1.0.0 - N/A

* Initial creation
