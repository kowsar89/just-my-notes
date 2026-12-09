---
title: How I Configured GitLab CLI with TLS Client Certificates on Ubuntu
date: 2026-11-19
categories:
  - Software
tags:
  - Linux
  - GitLab
  - glab
  - TLS
---

I needed to use a password-protected TLS client certificate to access a self-managed GitLab instance through GitLab CLI (`glab`) on Ubuntu.

My certificate was provided as a `.p12` (PKCS#12) file. I wanted `glab` to use it for HTTPS API requests without extracting the certificate and private key into separate files, and I wanted no passwords or tokens stored in plaintext.

I used `glab` 1.131.0 on Ubuntu with GNOME Keyring, the desktop's default keyring.

## Part 1: Storing the .p12 Certificate

A `.p12` file typically contains a client certificate and its private key, protected by a password. Several tools on my machine need the same certificate, so I keep one copy in a shared directory under my user configuration directory, outside any Git repositories, instead of a copy per tool.

### Step 1: Create the Certificate Directory

I created a directory for certificates:

```bash
mkdir -p ~/.config/certs
```

### Step 2: Place the Certificate in the Directory

I copied the `.p12` file into that directory and named it `example.p12`:

```text
~/.config/certs/
└── example.p12
```

The certificate file has `600` permissions, so only my user can read or modify it. Keeping a PKCS#12 file private matters because it usually includes the private key.

## Part 2: Signing In with the Token in the Keyring

`glab auth login` stores the access token in the OS keyring (the Secret Service on Linux) when one is available, and falls back to plaintext in `~/.config/glab-cli/config.yml` only when it isn't:

```bash
glab auth login --hostname gitlab.example.com
```

Here, `gitlab.example.com` stands for the actual GitLab hostname.

If a token was saved in plaintext earlier, running `glab auth login` again moves it into the keyring.

## Part 3: Configuring glab to Use the Certificate

### Step 1: Set the Client Certificate

I pointed `glab` at the shared certificate:

```bash
glab config set --host gitlab.example.com \
  client_cert "$HOME/.config/certs/example.p12"
```

The `client_cert` setting points directly to the `.p12` file. I didn't need to convert it to PEM or set a separate `client_key` path.

### Step 2: Save the .p12 Password

Because the `.p12` file is password-protected, `glab` also needs the password to unlock it. I entered the password without displaying it on the terminal, then saved it through `glab`:

```bash
read -rsp "Enter P12 password: " P12_PASSWORD
echo

glab config set --host gitlab.example.com \
  client_cert_password "$P12_PASSWORD"

unset P12_PASSWORD
```

The `read -s` option hides the password while typing it, and using a variable keeps the password out of shell history. The `unset` command only removes the shell variable; the password saved by `glab` stays.

With a working keyring, `glab` saves the password there rather than in its configuration file.

### Step 3: Check Nothing Secret Is in the Config File

To confirm that neither secret landed in plaintext, I checked the configuration file:

```bash
grep -E 'client_cert_password|token: [^,}]' ~/.config/glab-cli/config.yml
```

No output means both the token and the certificate password are in the keyring. The file still holds the `client_cert` path, which isn't secret.

## Part 4: Using a Different SSH Hostname

My Git remote and `glab` use different hostnames:

- **Git remote (SSH):** `gitlab-int.example.com`
- **GitLab API (HTTPS with TLS client certificate):** `gitlab.example.com`

I configured the SSH hostname for this GitLab instance with:

```bash
glab config set --host gitlab.example.com \
  ssh_host gitlab-int.example.com
```

This keeps the existing Git SSH remote unchanged while `glab` uses `gitlab.example.com` for API requests and its TLS client certificate settings.

## Part 5: Testing GitLab API Access

With everything configured, I checked my GitLab API access:

```bash
glab api user --hostname gitlab.example.com
```

This returns my GitLab user information if the connection and GitLab authentication work. A successful response alone does not confirm that the server requires mTLS; that depends on the server's TLS configuration.

## Final Thoughts

My `.p12` file is stored once, at:

```text
~/.config/certs/example.p12
```

`glab` reads it from there, and both its access token and the certificate password live in the OS keyring. The settings persist across terminal sessions and reboots, so I don't need to select the certificate or re-enter a password for every API request.

The relevant settings are covered in the [GitLab CLI connection guide](https://docs.gitlab.com/cli/connection/) and [configuration reference](https://docs.gitlab.com/cli/configuration/).
