# BloodHound CE - Changing Password

Use the instructions below if you forgot the password for the application user of BloodHound CE but have CLI access to the server

## Generate a new password

Install the necessary python library and either use the <a href="#semi">semi-manual way</a> or run the <a href="#automated">python script</a> to generate a new password

- Install library

```bash
pip install argon2-cffi
```

<br>

<details id="semi">
<Summary>Semi-manual way</Summary>

### Generate hash

```python
import argon2

# Don't change the constructor (kwargs values)
ph = argon2.PasswordHasher(memory_cost=1048576, time_cost=1, parallelism=8, hash_len=16, salt_len=16, encoding="utf-8")

# Choose your password
ph.hash(password=b"Shtut123!@#", salt=b"AAAAAAAAAAAAAAAA")
# Example output: '$argon2id$v=19$m=1048576,t=1,p=8$QUFBQUFBQUFBQUFBQUFBQQ$5A0uy/GPwSB+bWfCQFpsWg'

# Hash Structure: '$argon2{X}$v={V}$m={M},t={T},p={P}${salt}${digest}'
```

### Fix base64 padding

- Add padding (if needed) to `{salt}` and `{digset}` separately (refer to `Hash Structure` above) so it will be a valid base64
Use this onliner and append `=` until no errors (`base64: invalid input`) appears

```bash
echo -n "QUFBQUFBQUFBQUFBQUFBQQ==" | base64 -d >/dev/null
```

#### Example padding

- padding the salt

```bash
┌──(root㉿app)-[~]
└─# echo -n "QUFBQUFBQUFBQUFBQUFBQQ" | base64 -d >/dev/null
base64: invalid input

┌──(root㉿app)-[~]
└─# echo -n "QUFBQUFBQUFBQUFBQUFBQQ=" | base64 -d >/dev/null
base64: invalid input

┌──(root㉿app)-[~]
└─# echo -n "QUFBQUFBQUFBQUFBQUFBQQ==" | base64 -d >/dev/null
```

- padding the digest

```bash
┌──(root㉿app)-[~]
└─# echo -n "5A0uy/GPwSB+bWfCQFpsWg" | base64 -d >/dev/null
base64: invalid input

┌──(root㉿app)-[~]
└─# echo -n "5A0uy/GPwSB+bWfCQFpsWg=" | base64 -d >/dev/null
base64: invalid input

┌──(root㉿app)-[~]
└─# echo -n "5A0uy/GPwSB+bWfCQFpsWg==" | base64 -d >/dev/null
```
</details>

<br>

<details id="automated">
<Summary>Automated script</Summary>

- Run the following script, providing the password as an argument

```python
#!/usr/bin/env python3

from base64 import b64decode
import binascii
import argon2
import sys
import secrets

def padd(data: str) -> [str|None]:

  # If it took more than 3 iterations, we have a problem
  for i in range(3):
    try:
      b64decode(data.encode())
      return data # We'll get here only if no excption raised due to missing padding
    except binascii.Error as x:
      data += "="
    except Exception as e:
      exit("I failed. do it manually :( ")

  exit("Something's off")

def main() -> None:
    
  password = sys.argv[1]
  salt = secrets.token_urlsafe(8)

  ph = argon2.PasswordHasher(memory_cost=1048576, time_cost=1, parallelism=8, hash_len=16, salt_len=16, encoding="utf-8")
  full_hash = ph.hash(password=password.encode("utf-8"), salt=salt.encode("utf-8"))

  segments = full_hash.split(",")
  _, res_salt, res_password = segments[-1].split("$")

  adjusted_salt = padd(res_salt)
  adjusted_password = padd(res_password)

  full_hash = full_hash\
      .replace(res_salt, adjusted_salt)\
      .replace(res_password, adjusted_password)

  print(f"{full_hash=}")

if __name__ == "__main__":

  if len(sys.argv) != 2:
    exit("[!] Usage: ./make_bh_pass.py PASSWORD")

  main()
```
    
</details>

<br>

## Access PostgreSQL

- Access the postgresql container (After getting terminal access to the bloodhound server)

```bash
docker exec -it "bh-app-db-1" bash
```

- Login to PostgreSQL with the bloodhound user to the bloodhound DB

```bash
psql -U bloodhound -d bloodhound
```

- Get the UID of the user you wish to change password for (usually admin)

```sql
select principal_name, id from users;
```
<br>

## Update user's password

- Replace HASH and UID, and execute the following query to change the password

```sql
UPDATE auth_secrets SET digest='<HASH>' WHERE user_id='<UID>';
```

- Example query (Password is: `Shtut123!@#`)

```sql
UPDATE auth_secrets SET digest='$argon2id$v=19$m=1048576,t=1,p=8$QUFBQUFBQUFBQUFBQUFBQQ==$5A0uy/GPwSB+bWfCQFpsWg==' WHERE user_id='8d0f0ba4-43ec-4dbf-8193-31e5302702e8';
```