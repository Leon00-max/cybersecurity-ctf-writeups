# 🔓 Natas 11: When XOR "Encryption" Is Not Encryption

> A personal writeup of OverTheWire Natas level 11: the reasoning, where I got stuck, the breakthrough, and the real-world vulnerability class it mirrors.

![Level](https://img.shields.io/badge/level-Natas%2011-blue)
![Focus](https://img.shields.io/badge/focus-malleable%20crypto-orange)
![Use](https://img.shields.io/badge/use-educational-green)

---

## ⚠️ Ethics & Scope

This was practised **only** on the [OverTheWire Natas](https://overthewire.org/wargames/natas/) lab, which exists for this purpose. Never test these techniques on systems you don't own or have written permission to test. The password is redacted.

---

## 🎯 The challenge

Natas 11 shows a form that changes the page's background colour and says:

> *"Cookies are protected with XOR encryption."*

**Goal:** make the server believe I'm an admin so it reveals the password for natas12.

---

## 🔍 Reading the source

### 1. The default data
```php
$defaultdata = array("showpassword" => "no", "bgcolor" => "#ffffff");
```
The permission flag, `showpassword`, lives **inside the data the client stores**.

### 2. The "encryption"
```php
function xor_encrypt($in) {
    $key = '<censored>';
    $outText = '';
    for ($i = 0; $i < strlen($in); $i++) {
        $outText .= $in[$i] ^ $key[$i % strlen($key)];
    }
    return $outText;
}
```
A short key, **repeated** over the whole message.

### 3. Save and load
```php
setcookie("data", base64_encode(xor_encrypt(json_encode($d))));          // save
$tempdata = json_decode(xor_encrypt(base64_decode($_COOKIE["data"])), true); // load
```
Nothing signs or verifies the cookie. Whatever decodes into valid JSON with the right keys is trusted.

---

## 🧠 Read / Trust / Control

| Question | Answer |
|---|---|
| **Read** | The server reads the `data` cookie and decides admin status from it. |
| **Trust** | It trusts that nobody but the server can produce a valid cookie. |
| **Control** | I hold the cookie, **and I know what the plaintext looked like.** |

That last point is the whole level.

---

## 💡 The breakthrough: XOR is symmetric

```text
ciphertext = plaintext ⊕ key
     key   = ciphertext ⊕ plaintext
```

If I know a plaintext and its ciphertext, XOR gives me the **key**. Here I know both:

- **Ciphertext:** the cookie the server gave me (base64-decoded).
- **Plaintext:** `json_encode($defaultdata)`, because the source shows exactly what a fresh visitor's cookie contains.

This is a **known-plaintext attack**. Because the key repeats, the recovered stream shows a short repeating pattern, and that pattern is the key.

```mermaid
sequenceDiagram
    autonumber
    participant Me as 🧑‍💻 Me
    participant S as 🖥️ Server
    Me->>S: GET page (default cookie issued)
    S-->>Me: data = base64( JSON ⊕ key )
    Note over Me: Decode cookie → bytes<br/>XOR with known default JSON → key
    Me->>Me: Build JSON with showpassword = yes
    Me->>Me: XOR with recovered key, base64-encode
    Me->>S: GET page with forged cookie
    S-->>Me: ✅ Admin view, password revealed
```

---

## 🛠️ Solution sketch

```php
<?php
$defaultdata = array("showpassword" => "no", "bgcolor" => "#ffffff");
$cookie = "<paste cookie value here>";

function xor_with($text, $key) {
    $out = '';
    for ($i = 0; $i < strlen($text); $i++) $out .= $text[$i] ^ $key[$i % strlen($key)];
    return $out;
}

// 1. Recover the keystream: key = ciphertext XOR known plaintext
$keystream = xor_with(base64_decode($cookie), json_encode($defaultdata));
// The repeating pattern in $keystream is the key.

// 2. Forge a new cookie
$forged = array("showpassword" => "yes", "bgcolor" => "#ffffff");
echo base64_encode(xor_with(json_encode($forged), $key)); // $key = the repeating part
```
Put the output into the `data` cookie in your browser's dev tools, then reload.

---

## 😵 Where I got stuck

> ✍️ **TODO (my own words):** what I tried first, what failed, and what made it click.

*(Add your real experience here. This section is what makes the writeup yours.)*

---

## 🌍 Real-world mirror

This is **unauthenticated, malleable encryption**: confidentiality without integrity.

- **WEP (Wi-Fi):** RC4 keystream reuse and weak integrity let attackers recover keys and forge traffic.
- **ASP.NET padding oracle (MS10-070):** encrypted view-state and cookies could be decrypted and forged without the key.
- **Roll-your-own XOR / "encrypted" cookies and tokens:** still found in bug-bounty reports and legacy apps.

## 🛡️ How to fix it

| Mistake | Fix |
|---|---|
| Permission stored in a client cookie | Keep it server-side; the cookie holds only a random session ID |
| Home-made XOR cipher | Never write your own crypto |
| Encryption with no integrity check | Use authenticated encryption (AES-GCM, ChaCha20-Poly1305) or an HMAC |
| Predictable plaintext | Don't let attackers know what's inside the ciphertext |

---

## ✅ Key takeaways

1. **Encryption ≠ integrity.** Hiding data doesn't stop tampering.
2. **A repeating-key XOR is breakable** if you know any part of the plaintext.
3. **Never let the client decide its own privileges.** This is Natas 5 again, with a thicker disguise.
4. **Read the source first.** The answer was in the code the page gave me.
