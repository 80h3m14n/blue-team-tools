Rclone uses a mechanism called **password obscuring** to transform configuration passwords into strings that look encrypted.

The interesting part is that rclone uses the same AES-CTR mechanism in reverse when generating and revealing those values.


## **1. How rclone generates obscured passwords**

The process is essentially:

1. **Original password**: Plaintext value

2. **Generate random 16-byte initialization vector (IV)**

3. **AES-256-CTR transformation**: Uses rclone's embedded key

4. **Prepend the IV to ciphertext**

5. **Base64 URL-safe encoding**: Obscured password

The important detail is that the IV is generated randomly for each encryption operation.

Because the key is embedded in the application, anyone with access to the implementation can reproduce the decryption process.

This is why rclone's obscured passwords should not be treated as a secure secret-storage mechanism.

### **The actual Go implementation**

The generation function is called `Obscure()`. Conceptually, it looks like this:

```
func Obscure(input string) (string, error) {
    plaintext := []byte(input)

    iv := make([]byte, aes.BlockSize)
    if _, err := io.ReadFull(rand.Reader, iv); err != nil {
        return "", err
    }

    ciphertext := make([]byte, len(plaintext))
    if err := crypt(ciphertext, plaintext, iv); err != nil {
        return "", err
    }

    result := append(iv, ciphertext...)
    return base64.RawURLEncoding.EncodeToString(result), nil
}
```

This illustrates the format used by the implementation you found. Rclone's official documentation describes the same AES-CTR and Base64 approach.

You can also use rclone's built-in command:

```
rclone obscure "example-password"
```

Or provide the input through standard input:

```
echo "example-password" | rclone obscure -
```

These are intended for generating obscured configuration values.


## **2. Where rclone stores its configuration files**

The default configuration filename is:

`rclone.conf`

Here are the usual locations:

| Operating system | Default location               |
| ---------------- | ------------------------------ |
| Linux            | `~/.config/rclone/rclone.conf` |
| macOS            | `~/.config/rclone/rclone.conf` |
| Windows          | `%APPDATA%\rclone\rclone.conf` |

There are alternative locations, including an `rclone.conf` alongside the executable and the `XDG_CONFIG_HOME` directory.


### **Linux**

To find the configuration file:

```
rclone config file
```

To inspect the configuration directory:

```
ls -la ~/.config/rclone/
```

To check file permissions:

```
stat ~/.config/rclone/rclone.conf
```

### **Windows**

Open PowerShell:

```
rclone config file
```

You can also inspect the default directory:

```
explorer "$env:APPDATA\rclone"
```

### **macOS**

```
rclone config file
```

## **3. Understanding the configuration structure**

A typical configuration might look like this:

```
[gdrive]
type = drive
client_id = example-client-id
client_secret = example-client-secret
token = {"access_token":"..."}
```

A remote using a password-based backend might contain:

```
[remote]
type = example
user = example-user
pass = OBFUSCATED_VALUE
```

Notice that not every sensitive value is necessarily obscured. OAuth tokens and other credentials may be stored differently.


## **4. Obscuring versus encrypting the configuration**

Obfuscation is not encryption in the security sense.

| Feature                                     | Password obscuring         | Configuration encryption     |
| ------------------------------------------- | -------------------------- | ---------------------------- |
| Purpose                                     | Prevent casual observation | Protect stored configuration |
| Cryptography                                | AES-CTR                    | XSalsa20 + Poly1305          |
| Key                                         | Embedded static key        | Derived from user password   |
| Authentication                              | No                         | Yes                          |
| Protection against someone reading the file | Weak                       | Stronger                     |

Rclone supports actual configuration encryption through its configuration-password feature.


## **5. Useful commands to know**

| Command                          | Purpose                               |
| -------------------------------- | ------------------------------------- |
| `rclone config`                  | Interactive configuration manager     |
| `rclone config file`             | Display configuration file location   |
| `rclone config show`             | Display configuration                 |
| `rclone obscure VALUE`           | Generate an obscured value            |
| `rclone config touch`            | Create configuration file if missing  |
| `rclone config encryption check` | Check configuration encryption status |

See the official documentation: [Rclone configuration documentation](https://rclone.org/docs/)


## **rclone obscured-password decoder**

Run the script with an obscured value from a configuration you own or are authorized to inspect:

```Bash
go build -o rclone-decrypt rclone-decrypt.go
./rclone-decrypt 'YOUR_OBSCURED_VALUE'
```

Alternatively, run without compiling:

```
go run rclone-decrypt.go 'YOUR_OBSCURED_VALUE'
```

**Security takeaway:** Obscured passwords are not secure secret storage. Configuration encryption is a separate protection mechanism, and the configuration file should still be treated as sensitive.
