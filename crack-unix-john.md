# Crack weak unix password hashes (shadow files) with John the ripper

## Pre requisites
[Steal unix hashes](steal-unix-hashes)

## Intro
We will be using 'John the Ripper password cracker' to crack our stolen hashes.

## Activity
In the msfconsole type `loot` to find out the file paths of our stolen hashes, then  open another terminal and type `john` to see the options john excepts.

We're just going to use the default settings, these will auto detect the type of hash then try three modes:

1. single crack - uses GECOS fields as the password (firstname lastname username etc) and applies some mangling, replace i with 1 for example
2. wordlist - uses a default wordlist to crack passwords + mangling rules
3. incremental - a brute force attack

To try it out:

`john the-file-path-to-your-unshadowed-passwords.txt`

You can hit enter to view progress, you'll get something like:

`6g 0:01:08:34 74% 2/3 0.02284g/s 2784p/s 97648c/s 269491C/s day?..Hal?`

The first part 6g means 6 passwords have been guessed, you can stop at any point and see the passwords by hitting ctrl-c then:

`john the-file-path-to-your-unshadowed-passwords.txt --show`

## Extensions
