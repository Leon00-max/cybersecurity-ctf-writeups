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

The struggle was the lesson, so I'm keeping it in.

**1. A wall of symbols.** Three functions, a loop, a `%` operator and a `<censored>` key. I read the source twice and still didn't know what I was supposed to do with it.

**2. The false hope.** Then I saw `xor_encrypt()` and thought: *XOR is reversible, so I'll just reverse it.* But reversing XOR needs the key, and the key was exactly what I didn't have. I'd understood the concept without noticing that the level hides the one thing the concept requires.

**3. The two halves I couldn't see.** I knew the idea, "XOR the cookie with the known plaintext", but I couldn't see that the plaintext was already in front of me as `$defaultdata`, and that the cookie in my browser was the other half. I was staring at both pieces without realising they were a pair.

**4. The clue I almost missed.** Re-reading the code, I noticed `$_COOKIE["data"]` and knew the cookie had to be part of the puzzle. What I still didn't know was which operation to run, in what order, and what to do with the result.

**5. Going to a sandbox.** So I stopped theorising and opened an online PHP editor ([onlinephp.io](https://onlinephp.io/)). I pasted in the functions, fed in my cookie and watched what came out. That's where the key finally appeared, and where I forged my first working cookie. The sandbox wasn't a shortcut. It was where the theory became something I could touch.

### 💡 What I'd do differently
- **Look for pairs early.** When a puzzle needs two inputs, the source usually hands you one. Ask: *what do I already know, and what do I still need to fetch?*
- **Understanding isn't doing.** Knowing that XOR is reversible is different from performing the XOR. Most of the real learning happens in that gap.
- **Test sooner.** A live editor shows you what the code does faster than staring at it.

Once it worked, the magic disappeared. It was a loop, a key and a mathematical property that cuts both ways. Getting there meant working through a lot of confusion, and I think that is what this level is designed to teach.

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
