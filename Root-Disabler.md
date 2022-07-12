# Introduction

`root-locker.sh` locks and removes the root account's password (if one is set). This prevents users from successfully logging into the root account via `su`. Note that it doesn't not prevent users from becoming root via methods such as `sudo su`.

Example output:

```txt
We will now disable the root account. Press [Enter] to continue.
username = hunter
user password:

dsenableroot:: ***Successfully disabled root user.
```

## Change Log

### v1.0.2 - 2022-07-12

#### Changed

- Changed how the variables used to change the color of output text, are formatted, in the hopes of increasing portability.

### v1.0.1 - 2020-09-20

#### Changed

- Renamed file.

### v1.0.0 - N/A

- Initial creation.
