# WebAuthn

Web Authentication is the web standard behind passkeys. It lets people sign in to a website with their phone, computer or security key instead of a password.

- **Documentation:** [Web Authentication Level 3](https://www.w3.org/TR/webauthn-3/)
- **Publisher:** [W3C](https://www.w3.org/groups/wg/webauthn/)
- **Version:** Level 3, 25 August 2026. [Level 4](https://www.w3.org/TR/webauthn/) is an early draft
- **License:** [W3C Software and Document License](https://www.w3.org/copyright/software-license/), with royalty-free commitments from working group members. See the note on patents below

## Purpose

A password is a secret that you have to share with the website. It can be guessed, stolen from the site or typed into a fake one. With WebAuthn, the secret stays with you. The website only gets a public key, which can check your signature but can't be used to sign in.

## When to use it

Use it when your own website or app handles the sign-in, either instead of a password or as a second step after it.

It proves that the same person is back, but not what their name is. If you would rather leave the sign-in to another provider, use [OpenID Connect](../openid-connect/README.md). The two work well together: the provider can use WebAuthn to check the person, and OpenID Connect to tell your app. You also need a way to help people who have lost their devices. The checks on the server are easy to get wrong, so use an existing library.

**Patents:** W3C lists [patent disclosures](https://www.w3.org/groups/wg/webauthn/ipr/) for WebAuthn and takes no position on them. Visa disclosed eight patents and applications in 2016, and excluded claims in them from the royalty-free commitment. A W3C advisory group [concluded in 2017](https://www.w3.org/2017/03/webauthn-pag-report.html) that they don't apply to WebAuthn. Okta disclosed [a US patent](https://www.w3.org/standards/licensing/patents/213/) in January 2026, and the entry gives no licence terms. Take advice if this matters to you.

## Context

WebAuthn grew out of work by the [FIDO Alliance](https://fidoalliance.org/passkeys/), which also publishes CTAP, the protocol between a computer and a separate device such as a security key. Together they are known as FIDO2. [passkeys.dev](https://passkeys.dev/device-support/) shows which systems and browsers support them.

"Passkey" is the everyday name for a WebAuthn credential that the device can find by itself, so that the person doesn't have to type a username.

## Data model

Every credential is a pair of keys, made for one account on one website. The private key can sign things, and stays with the person. The public key can check those signatures, and goes to the website.

```mermaid
classDiagram
  class RelyingParty["Relying Party"] {
    id
    name
  }
  class UserAccount["User account"] {
    id
    name
    displayName
  }
  class CredentialRecord["Credential record"] {
    id
    publicKey
    signCount
    transports
    backupState
  }
  class Authenticator
  class CredentialSource["Public key credential source"] {
    id
    privateKey
    rpId
    userHandle
  }

  RelyingParty "1" --> "*" UserAccount : has
  UserAccount "1" --> "*" CredentialRecord : signs in with
  Authenticator "1" --> "*" CredentialSource : keeps
  CredentialRecord "1" --> "1" CredentialSource : public half of
```

The boxes and fields are the standard's own, and the relation labels are descriptions. The website keeps the accounts and credential records. The person's authenticator keeps the credential sources, with the private keys.

### The website

The standard calls the website the Relying Party, because it relies on the result. Its `id` is a domain name, such as `shop.example`. A credential only works for that domain and the addresses below it.

The website gives each account an `id`, which the device stores as the `userHandle`. It must not contain personal details such as an email address. `name` and `displayName` are for people, who may have to choose between two accounts.

### The authenticator

The authenticator creates the keys and signs with them. It can be part of a phone or computer, a security key on a keyring, or a password manager.

It also checks that a person is there, in one of two ways. "User present" only means that someone touched the device. "User verified" means that the device recognised them, by fingerprint, face or PIN. The website can ask for the second, which makes one step as good as two: having the device, and being able to unlock it.

People often worry that the website gets their fingerprint. It doesn't. The check happens on the device, and the website only learns whether it succeeded.

### Credentials

What the website stores isn't secret. If its database leaks, nobody can sign in with the public keys.

Some credentials never leave the device that made them. Others, called synced passkeys, are copied between a person's devices by the maker of the system or by a password manager. The website can tell the difference from two values. Backup eligibility says whether a credential can be copied, and `backupState` says whether it has been.

`signCount` can help to spot a copied key. The device may count its signatures, and a number that doesn't go up is suspicious. Many synced passkeys always report 0, so the website can't depend on it.

### What gets signed

Two pieces of data are signed at each sign-in:

- The client data comes from the browser. It has the `challenge`, which is a random value from the website, and the `origin`, which is the address that the person is really on.
- The authenticator data comes from the device. It has a hash of the website's domain, the results of the checks on the person, and `signCount`.

The person never sees either one, and can't be talked into changing them.

### Example

Alice signs in to the fictional website `shop.example` with a passkey on her phone. This is what the browser hands to the page, in the JSON form that the standard defines. The signature is made up, so it won't pass a real check:

```json
{
  "id": "SRPy0379Ry7aAuXz8nbb9w",
  "rawId": "SRPy0379Ry7aAuXz8nbb9w",
  "type": "public-key",
  "response": {
    "clientDataJSON": "eyJ0eXBlIjoid2ViYXV0aG4uZ2V0IiwiY2hhbGxlbmdlIjoiOExyT2F6bHcxdmlFYjNnenJVcVhiQSIsIm9yaWdpbiI6Imh0dHBzOi8vc2hvcC5leGFtcGxlIiwiY3Jvc3NPcmlnaW4iOmZhbHNlfQ",
    "authenticatorData": "D1lGPGBsWw5dPagfNuP3wXWsIwxg51whRM47dSJHYHwdAAAAAA",
    "signature": "c2hvcnRlbmVkLWV4YW1wbGUtc2lnbmF0dXJl",
    "userHandle": "Y3VzdC0yMDQxNw"
  },
  "clientExtensionResults": {}
}
```

The values are encoded as text. Decoded, `clientDataJSON` is:

```json
{
  "type": "webauthn.get",
  "challenge": "8LrOazlw1viEb3gzrUqXbA",
  "origin": "https://shop.example",
  "crossOrigin": false
}
```

The website uses `id` to find the public key, and `userHandle` to find the account, which is `cust-20417`. The `challenge` and `origin` show that this answer belongs to this sign-in, on the real website. The authenticator data says that Alice was present and verified, that the passkey is backed up, and that `signCount` is 0. No name or password is sent.

### What is left out

- **[Attestation](https://www.w3.org/TR/webauthn-3/#sctn-attestation):** proof of which model of device made the credential. Companies may need it, but most websites don't ask for it.
- **[Extensions](https://www.w3.org/TR/webauthn-3/#sctn-extensions):** optional additions, such as storing a small amount of data with a credential.
- **[Algorithms](https://www.w3.org/TR/webauthn-3/#sctn-alg-identifier):** the website lists the kinds of key it accepts, and the device picks one.

## Message flow

There are two exchanges, which the standard calls ceremonies because a person takes part in them. Both involve the authenticator, the browser and the website. The standard defines what the browser and the authenticator do and what the website must check. How the page and its server talk to each other is up to the website.

Alice first creates a passkey:

```mermaid
sequenceDiagram
  participant A as Alice's phone (authenticator)
  participant B as Browser
  participant W as shop.example
  B->>W: add a passkey
  W-->>B: challenge, rp, user
  B->>A: authenticatorMakeCredential
  Note over A: Alice unlocks with her fingerprint, new key pair
  A-->>B: credential id, public key, authenticator data
  B->>W: the same, with the client data
  Note over W: checks it and stores the public key
  W-->>B: passkey added
```

The website needs to know who Alice is before this step. She has either just opened her account or signed in some other way.

Later, she signs in with it:

```mermaid
sequenceDiagram
  participant A as Alice's phone (authenticator)
  participant B as Browser
  participant W as shop.example
  B->>W: sign in
  W-->>B: new challenge
  B->>A: authenticatorGetAssertion
  Note over A: Alice unlocks with her fingerprint
  A-->>B: authenticator data, signature, userHandle
  B->>W: the same, with the client data
  Note over W: checks it with the stored public key
  W-->>B: signed in
```

### What the website checks

The website must check that the `challenge` is the one it just sent, that the `origin` is its own, that the hash matches its domain and that the signature fits the public key. It must also check that a person was present, and verified if it asked for that.

The challenge is different every time. An answer that someone recorded earlier is therefore useless.

### Why a fake website fails

Suppose that Alice follows a link to `sh0p.example`, which looks the same. Her phone has no passkey for that domain, so it has nothing to offer. The fake site can't ask for the real one either, because the browser only lets a page use its own domain. A password has no such protection, as it depends on Alice noticing the wrong address.

### When a device is lost

A synced passkey is still on Alice's other devices. One that was tied to the lost phone is gone, and the standard has no way to recover it. That is why websites should let people add more than one credential, and why the website needs another way back in. That way should be strong, because an attacker will try the easiest route.

The flow leaves out signing in on a computer with a [phone nearby](https://www.w3.org/TR/webauthn-3/#sctn-usecase-consumer-mdc) and offering passkeys as the person fills in a form. The standard has the [full list of checks](https://www.w3.org/TR/webauthn-3/#sctn-verifying-assertion).
