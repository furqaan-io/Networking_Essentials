# ENCRYPTION – COMPLETE STUDY NOTES
## Computer Networks | Cryptography

**Learning level:** Beginner to Intermediate  
**Structure:** Chronological + Conceptual + Practical

# TABLE OF CONTENTS

1. Fundamentals of Encryption
2. Historical Evolution of Encryption
3. How Encryption Works
4. Types of Cryptography
5. Major Encryption Algorithms
6. Encryption Protocols and Their Applications
7. TCP Three-Way Handshake
8. TCP Handshake vs TLS Handshake
9. TLS 1.3 Encryption Process
10. SSH Encryption Process
11. Real-World Applications of Encryption
12. Important Comparisons
13. Complete Overview of Modern Secure Communication

---

# 1. FUNDAMENTALS OF ENCRYPTION

## 1.1 What is Encryption?

Encryption is the process of converting readable information (plaintext) into an unreadable format (ciphertext) using a cryptographic algorithm and a key.

Its main purpose is to prevent unauthorized individuals from understanding information, even if they intercept it.

### Example

Suppose Alice wants to send a confidential message to Bob.

**Original message (Plaintext):**

`My password is ABC123`

After encryption, the message becomes ciphertext.

**Encrypted message (Ciphertext):**

`8F2A91C7D4B6E03...`

The ciphertext above is illustrative.

Bob uses the appropriate decryption key to recover the original message.

### Encryption Flowchart

```mermaid
flowchart TD
    A["Original Message (Plaintext)"] --> B["Encryption Algorithm"]
    K["Cryptographic Key"] --> B
    B --> C["Encrypted Message (Ciphertext)"]
    C --> D["Transmission Over Network"]
    D --> E["Decryption Algorithm"]
    K2["Correct Decryption Key"] --> E
    E --> F["Original Message Recovered"]
```

## 1.2 Important Components

| Component | Meaning |
|---|---|
| Plaintext | Original readable information |
| Ciphertext | Encrypted information |
| Encryption | Converting plaintext into ciphertext |
| Decryption | Recovering plaintext |
| Algorithm | Mathematical procedure used for cryptographic operations |
| Key | Cryptographic value controlling an operation |
| Cryptanalysis | Study of analysing or breaking cryptographic systems |

## 1.3 What Does Encryption Protect?

Modern cryptography supports three important security objectives:

**1. Confidentiality:** Prevents unauthorized people from reading information.

Example: A stranger intercepting your banking transaction cannot understand its encrypted contents without the required keys.

**2. Integrity:** Helps detect unauthorized modification of information.

Example: An attacker changes a message during transmission. An authenticated encryption mechanism detects the modification.

**3. Authentication:** Helps establish the identity of a communicating party.

Example: Your browser verifies a website's digital certificate to authenticate the website.

Important distinction: Encryption alone does not automatically provide all three properties. Modern systems combine encryption with authentication and integrity mechanisms.

## 1.4 Encryption vs Hashing vs Encoding

| Feature | Encryption | Hashing | Encoding |
|---|---|---|---|
| Purpose | Confidentiality | Integrity verification and related applications | Data representation |
| Reversible | Yes, with appropriate key | Designed to be one-way | Yes |
| Secret key | Required in conventional keyed encryption | Not required for ordinary hashing | Not required |
| Example | AES | SHA-256 | Base64 |
| Application | Secure communication | Password verification and file integrity | Data formatting |

**Remember:**
- Encryption is reversible with the appropriate key.
- Hashing is designed to be one-way.
- Encoding is not a security mechanism.

---

# 2. HISTORICAL EVOLUTION OF ENCRYPTION

Encryption evolved from manually hiding written messages into sophisticated mathematical systems protecting digital communication.

## 2.1 Ancient Period – Scytale Cipher

The Scytale cipher was used by ancient Spartans for military communication.

**Working:**
1. A strip of parchment was wrapped around a cylindrical rod.
2. The message was written along the rod.
3. When the strip was removed, the letters appeared scrambled.
4. The recipient needed a rod of matching dimensions to read the message.

**Application:** Military communication.

**Limitation:** Anyone discovering the correct rod dimensions could recover the message.

## 2.2 Ancient Rome – Caesar Cipher

Associated with Julius Caesar.

It uses a fixed shift to replace each letter with another letter.

Example with a shift of three:

| Original | Encrypted |
|---|---|
| A | D |
| B | E |
| C | F |
| HELLO | KHOOR |

**Application:** Historical military messages.

**Limitation:** Very weak because there are only 25 possible non-zero shifts in the English alphabet. Brute force can reveal the original message.

## 2.3 Middle Ages – Substitution and Transposition

Two major techniques developed.

**Substitution cipher:** Replaces original characters with different characters.

**Transposition cipher:** Changes the positions of characters without changing the characters themselves.

Example:

Original: `ATTACK`

Illustrative rearrangement: `TATACK`

**Advantage:** More flexibility than a simple fixed Caesar shift.

**Limitation:** Frequency analysis and other cryptanalytic techniques can expose many classical substitution systems.

## 2.4 Renaissance – Vigenère Cipher

The Vigenère cipher uses a keyword to determine different letter shifts.

Example:

Plaintext: `ATTACK`

Key: `LEMONL`

Ciphertext: `LXFOPV`

Unlike Caesar encryption, the same plaintext letter can produce different ciphertext letters depending on its position and key character.

**Advantage:** Makes basic frequency analysis more difficult.

**Limitation:** Repeating key patterns can be discovered through statistical analysis.

## 2.5 20th Century – Enigma Machine

Enigma was an electromechanical encryption machine used by Nazi Germany during World War II.

**Working:**
1. The operator typed a letter.
2. Electrical signals passed through rotating components.
3. The machine substituted the letter according to its changing internal configuration.
4. The recipient used a suitably configured machine to recover the message.

**Application:** Military communication.

**Advantage:** Its changing substitutions made manual cryptanalysis significantly harder.

**Limitation:** Weaknesses in operating procedures, predictable message structures and cryptanalytic breakthroughs helped Allied codebreakers break Enigma communications.

## 2.6 1970s – DES

Data Encryption Standard (DES) became a major standardized computer encryption algorithm.

- Adopted as a US federal standard in 1977.
- Symmetric block cipher.
- 56-bit effective key.
- 64-bit block size.
- Uses 16 rounds.

**Application:** Historical banking and commercial systems.

**Limitation:** Its 56-bit key became vulnerable to brute-force attacks as computing power increased.

## 2.7 1976–1977 – Public-Key Cryptography

Whitfield Diffie and Martin Hellman introduced the concept of public-key cryptography in 1976.

The major problem was key distribution.

Previously, two parties generally needed to arrange a shared secret before secure communication.

Public-key cryptography introduced a different approach involving mathematically related public and private keys.

Diffie–Hellman key exchange enabled two parties to establish shared secret material over an insecure channel.

RSA was introduced in 1977.

**Importance:** It changed the way strangers could establish secure communication without directly transmitting a shared secret key.

## 2.8 1990s–2000s – Modern Internet Encryption

Major developments:

- SSL: Early secure web communication.
- TLS: Successor to SSL.
- SSH: Secure remote access.
- AES: Modern symmetric encryption standard.
- IPsec: Network-layer security.

AES was selected in 2000 and standardized in 2001.

It supports 128-bit, 192-bit and 256-bit keys.

## 2.9 2010s–Present – Modern Cryptography

Modern systems increasingly use:

- TLS 1.3.
- AES-GCM.
- ChaCha20-Poly1305.
- Elliptic Curve Cryptography.
- Ephemeral Diffie–Hellman key exchange.
- Post-Quantum Cryptography.

The major development is the combination of encryption, authentication, integrity protection and secure key management.

### Historical Evolution Flowchart

```mermaid
flowchart TD
    A["Ancient Period"] --> B["Scytale and Caesar Cipher"]
    B --> C["Middle Ages"]
    C --> D["Substitution and Transposition"]
    D --> E["Renaissance"]
    E --> F["Vigenère Cipher"]
    F --> G["World War II"]
    G --> H["Enigma Machine"]
    H --> I["1970s"]
    I --> J["DES and Public-Key Cryptography"]
    J --> K["1990s–2000s"]
    K --> L["SSL, TLS, SSH and AES"]
    L --> M["2010s–Present"]
    M --> N["TLS 1.3, AEAD and Post-Quantum Cryptography"]
```

---

# 3. HOW ENCRYPTION WORKS

## 3.1 Basic Encryption Process

Suppose Alice wants to communicate with Bob.

1. Alice prepares a plaintext message.
2. The encryption algorithm processes it using a cryptographic key.
3. The resulting ciphertext is transmitted.
4. Bob receives the ciphertext.
5. Bob uses the appropriate decryption operation and key.
6. The original plaintext is recovered.

```mermaid
flowchart TD
    A["Alice: Plaintext"] --> B["Encryption Algorithm"]
    C["Secret or Appropriate Key"] --> B
    B --> D["Ciphertext"]
    D --> E["Communication Network"]
    E --> F["Bob: Decryption"]
    G["Correct Key"] --> F
    F --> H["Original Plaintext"]
```

## 3.2 Cryptographic Key

A cryptographic key is a value used to control encryption, decryption, key agreement or authentication operations.

Two major categories:

**Secret key:** Must remain confidential and is used in symmetric cryptography.

**Public/private key pair:** The public key can be distributed, while the private key must remain protected.

## 3.3 What Happens If a Key Is Compromised?

Suppose a company stores encrypted customer records using AES.

An attacker steals the AES encryption key.

If the attacker also obtains the encrypted database, they may be able to decrypt the customer records.

Therefore, secure key generation, storage, access control, rotation and revocation are essential.

---

# 4. TYPES OF CRYPTOGRAPHY

There are three major approaches.

## 4.1 Symmetric-Key Encryption

Symmetric encryption uses the same secret key for encryption and decryption.

### Working

1. Alice and Bob share a secret key.
2. Alice encrypts the message using that key.
3. Bob receives the ciphertext.
4. Bob uses the same key to decrypt it.

```mermaid
flowchart TD
    A["Alice: Plaintext"] --> B["Encryption"]
    K["Shared Secret Key"] --> B
    B --> C["Ciphertext"]
    C --> D["Network"]
    D --> E["Decryption"]
    K --> E
    E --> F["Bob: Plaintext"]
```

**Algorithms:** AES, DES, 3DES and ChaCha20.

**Advantages:**
- Fast and computationally efficient.
- Suitable for large amounts of data.
- Widely used in databases, disks and network communication.

**Limitations:**
- Both parties need to obtain the same secret key securely.
- If the key is stolen, protected information may be exposed.
- Managing separate keys for many communicating users becomes difficult.

**Real-world example:** A bank uses AES to encrypt stored customer records.

## 4.2 Asymmetric-Key Encryption

Asymmetric cryptography uses two mathematically related keys:

1. Public key.
2. Private key.

The public key can be shared, but the private key must remain secret.

### Working

1. Bob generates a public/private key pair.
2. Bob shares his public key.
3. Alice encrypts a message using Bob's public key.
4. Bob decrypts it using his private key.

```mermaid
flowchart TD
    A["Bob Generates Key Pair"] --> B["Public Key Shared"]
    A --> C["Private Key Kept Secret"]
    B --> D["Alice Encrypts Message"]
    D --> E["Ciphertext"]
    E --> F["Bob Uses Private Key"]
    C --> F
    F --> G["Original Message"]
```

**Algorithms:** RSA and elliptic-curve cryptographic systems.

**Advantages:**
- Supports secure key establishment.
- Enables digital signatures.
- Helps authenticate communicating parties.
- Does not require a previously shared secret for public-key encryption.

**Limitations:**
- Generally slower than symmetric encryption.
- Public keys require trustworthy identity binding.
- Compromise of private keys can undermine security.

**Real-world example:** Website certificates and digital signatures used in secure web communication.

**Important:** Digital signatures are not simply encryption in reverse. They use a separate signing and verification operation.

## 4.3 Hybrid Encryption

Hybrid encryption combines symmetric and asymmetric cryptography.

Asymmetric mechanisms establish or authenticate shared secrets. Symmetric mechanisms protect the actual communication.

### Working

1. Client and server initiate communication.
2. They perform authenticated key agreement.
3. Both derive shared session secrets.
4. Symmetric traffic keys are generated.
5. Actual application data is protected using symmetric authenticated encryption.

```mermaid
flowchart TD
    A["Client and Server"] --> B["Public-Key Authentication and Key Agreement"]
    B --> C["Shared Secret Material"]
    C --> D["Derive Symmetric Session Keys"]
    D --> E["AES-GCM or ChaCha20-Poly1305"]
    E --> F["Encrypted Application Data"]
```

**Advantages:**
- Combines efficient bulk encryption with public-key key establishment.
- Suitable for internet-scale communication.
- Supports secure sessions between previously unconnected parties.

**Limitations:**
- Requires correct implementation of multiple cryptographic mechanisms.
- Security depends on authentication, random number generation and key management.
- Compromised endpoints can expose plaintext.

**Real-world example:** HTTPS using TLS.

---

# 5. MAJOR ENCRYPTION ALGORITHMS

## 5.1 DES – Data Encryption Standard

**Category:** Symmetric block cipher.

**Working:**
- Uses a 56-bit effective key.
- Operates on 64-bit blocks.
- Uses 16 rounds of operations.

**Advantages:**
- Historically important.
- Established standardized computer encryption.
- Relatively straightforward hardware implementation.

**Limitations:**
- Small key size makes brute-force attacks practical.
- Obsolete for modern security.

**Application:** Historical banking and commercial systems.

## 5.2 3DES – Triple DES

**Category:** Symmetric block cipher.

3DES applies DES three times, conventionally in an Encrypt–Decrypt–Encrypt sequence.

```mermaid
flowchart TD
    A["Plaintext"] --> B["DES Encryption"]
    B --> C["DES Decryption"]
    C --> D["DES Encryption"]
    D --> E["Ciphertext"]
```

**Advantages:**
- Improved security compared with single DES.
- Allowed older DES-based systems to transition gradually.

**Limitations:**
- Slower than AES.
- Retains a 64-bit block size.
- Deprecated for new protection because of security and performance limitations.

**Application:** Legacy financial and payment systems.

## 5.3 AES – Advanced Encryption Standard

**Category:** Symmetric block cipher.

AES is widely used in modern computing.

| Version | Key Size | Rounds |
|---|---:|---:|
| AES-128 | 128 bits | 10 |
| AES-192 | 192 bits | 12 |
| AES-256 | 256 bits | 14 |

All AES versions use a 128-bit block size.

### How AES Works

The main transformations include:

1. SubBytes: Substitutes bytes.
2. ShiftRows: Shifts rows.
3. MixColumns: Mixes data within columns.
4. AddRoundKey: Combines data with a round key.

```mermaid
flowchart TD
    A["Plaintext Block"] --> B["Initial AddRoundKey"]
    B --> C["SubBytes"]
    C --> D["ShiftRows"]
    D --> E["MixColumns"]
    E --> F["AddRoundKey"]
    F --> G["Repeated Rounds"]
    G --> H["Final Round Without MixColumns"]
    H --> I["Ciphertext"]
```

**Advantages:**
- Strong security when properly implemented.
- Efficient in hardware and software.
- Multiple key lengths.
- Widely supported.

**Limitations:**
- Requires secure key management.
- Incorrect nonce or initialization-vector handling can compromise security.
- AES alone does not guarantee integrity.
- A stolen key can expose protected data.

**Applications:** Wi-Fi, HTTPS, VPNs, disk encryption and databases.

## 5.4 RSA

**Category:** Asymmetric cryptographic algorithm.

RSA relies on mathematical properties related to factoring large composite numbers.

### Working

1. Generate a public/private key pair.
2. Share the public key.
3. Use the public key for encryption or verification-related operations.
4. Use the private key for decryption or signing-related operations.

**Advantages:**
- Supports public-key encryption.
- Supports digital signatures.
- Useful for authenticated digital communication.

**Limitations:**
- Slower than symmetric encryption.
- Requires secure padding and appropriate key sizes.
- Not resistant to sufficiently powerful quantum computers.

**Applications:** Digital signatures, certificates and legacy public-key encryption systems.

**Important:** TLS 1.3 does not support RSA key transport, although RSA signatures remain supported.

## 5.5 ECC – Elliptic Curve Cryptography

ECC uses mathematical properties of elliptic curves over finite fields.

Common applications include:

- ECDH: Key agreement.
- ECDSA: Digital signatures.
- EdDSA: Digital signatures.

**Advantages:**
- Smaller keys for comparable classical security levels.
- Efficient public-key operations.
- Useful in mobile and resource-constrained systems.

**Limitations:**
- Correct implementation and curve selection are essential.
- Not resistant to sufficiently powerful quantum computers.
- ECC is a family of techniques, not one single encryption algorithm.

**Applications:** TLS key agreement, certificates, digital signatures and secure mobile communication.

## 5.6 ChaCha20-Poly1305

ChaCha20 is a symmetric stream cipher.

Poly1305 is an authentication mechanism.

Together they provide authenticated encryption.

**Working:**
1. ChaCha20 generates a keystream.
2. The keystream is combined with plaintext to produce ciphertext.
3. Poly1305 produces an authentication tag.
4. The receiver verifies the tag and recovers the plaintext.

**Advantages:**
- Efficient software implementation.
- Performs well without dedicated AES hardware.
- Provides confidentiality and integrity when used correctly.

**Limitations:**
- Reusing a nonce with the same key can be catastrophic.
- Correct implementation remains essential.
- Does not protect against compromised endpoints.

**Applications:** TLS and SSH.

---

# 6. ENCRYPTION PROTOCOLS AND THEIR APPLICATIONS

An encryption protocol defines how devices negotiate cryptographic algorithms, authenticate communicating parties, establish keys and protect transmitted information.

A protocol may combine several algorithms.

## 6.1 SSL – Secure Sockets Layer

SSL was developed by Netscape in the 1990s.

**Purpose:** Protect communication between browsers and web servers.

### Working

1. Browser connects to a web server.
2. Server presents its digital certificate.
3. Cryptographic parameters are negotiated.
4. Session keys are established.
5. Communication is encrypted.

**Advantages:**
- Established the foundation of secure web communication.
- Enabled early protected e-commerce and banking communication.

**Limitations:**
- SSL versions contain known security weaknesses.
- SSL 2.0 and SSL 3.0 are deprecated.
- Should not be used for modern communication.

**Historical application:** Early online banking and e-commerce.

## 6.2 TLS – Transport Layer Security

TLS evolved from SSL and is the modern protocol for securing application communication.

**Purpose:** Protect communication against eavesdropping, tampering and impersonation.

### Working

1. Client initiates communication.
2. Both parties negotiate TLS parameters.
3. Server authentication takes place.
4. Shared secret material is established.
5. Session traffic keys are derived.
6. Application data is encrypted and authenticated.

**Common mechanisms:**
- ECDHE for key agreement.
- RSA, ECDSA or EdDSA signatures for authentication.
- AES-GCM or ChaCha20-Poly1305 for application data.
- HKDF for key derivation.

**Advantages:**
- Confidentiality.
- Integrity.
- Server authentication.
- Forward secrecy with ephemeral key exchange.

**Limitations:**
- Incorrect certificate validation creates security risks.
- Compromised endpoints can expose plaintext.
- Metadata is not completely hidden.
- Weak configurations can undermine protection.

**Applications:** Banking, shopping, APIs, cloud platforms and email services.

## 6.3 HTTPS

HTTPS is HTTP protected by TLS.

It is not a separate encryption algorithm.

### Working

1. User enters an HTTPS website address.
2. Browser establishes a TCP connection in ordinary TCP-based HTTPS.
3. TLS handshake establishes a secure channel.
4. HTTP requests and responses travel through that protected channel.

```mermaid
flowchart TD
    A["User Opens Website"] --> B["DNS Resolution"]
    B --> C["TCP Three-Way Handshake"]
    C --> D["TLS Handshake"]
    D --> E["Certificate Verification"]
    E --> F["Session Keys Established"]
    F --> G["Encrypted HTTP Requests and Responses"]
```

**Advantages:**
- Protects login credentials and payment information in transit.
- Helps prevent network attackers from reading or modifying traffic.
- Authenticates websites through certificates.

**Limitations:**
- Does not guarantee that a website is honest.
- Does not protect compromised endpoints.
- Does not hide all metadata.

**Application:** Online banking, shopping, social media and APIs.

## 6.4 SSH – Secure Shell

SSH provides secure remote access to computers and servers.

It normally operates over TCP port 22.

**Purpose:**
- Remote login.
- Command execution.
- Secure file transfer.
- Server administration.
- Tunnelling.

### Working

1. Client connects to SSH server.
2. Both sides negotiate algorithms.
3. Key exchange establishes shared secret material.
4. Server proves its identity using its host key.
5. Session encryption keys are derived.
6. User authenticates.
7. Encrypted remote communication begins.

**Advantages:**
- Protects commands and responses.
- Provides server authentication.
- Supports public-key user authentication.
- Supports SFTP and secure tunnelling.

**Limitations:**
- Unknown host keys must be verified.
- Weak passwords can be attacked.
- Stolen private keys can permit unauthorized access.
- Poor server configuration weakens protection.

**Application:** Remote Linux administration, cloud server management and software deployment.

## 6.5 IPsec

IPsec is a collection of protocols that secures communication at the IP network layer.

### Main Components

**AH – Authentication Header**

Provides integrity and authentication but not confidentiality.

**ESP – Encapsulating Security Payload**

Can provide encryption, integrity and authentication.

### Working

1. Two network endpoints initiate communication.
2. IKE negotiates security parameters and keys.
3. Security Associations are established.
4. IP packets are protected.
5. The receiving endpoint verifies and decrypts packets.

```mermaid
flowchart LR
    A["Office Network A"] --> B["IPsec VPN Gateway"]
    B --> C["Encrypted VPN Tunnel"]
    C --> D["IPsec VPN Gateway"]
    D --> E["Office Network B"]
```

**Advantages:**
- Protects traffic between entire networks.
- Operates independently of individual applications.
- Useful for remote-access and site-to-site VPNs.

**Limitations:**
- Configuration can be complex.
- NAT and firewall interactions can cause difficulties.
- Incorrect security policies undermine protection.

**Application:** Connecting corporate offices securely.

## 6.6 WPA2 and WPA3

These protocols protect wireless communication.

### WPA2

- Commonly uses AES-based CCMP.
- Protects wireless traffic between devices and access points.
- Widely used in home and office networks.

### WPA3

- Introduces SAE authentication in Personal mode.
- Improves resistance to offline password-guessing attacks.
- Uses modern AES-based protection in its standard configurations.

**Advantages:**
- Protects wireless communication.
- Authenticates network users.
- WPA3 improves password-based authentication security.

**Limitations:**
- Weak passwords remain problematic.
- Older hardware may not support WPA3.
- Router misconfiguration can weaken protection.

**Application:** Home Wi-Fi, offices, universities and public wireless networks.

## 6.7 PGP and S/MIME

PGP and S/MIME are systems used to protect email communication.

### Working

1. Sender creates an email.
2. A random symmetric session key encrypts the email.
3. The session key is protected using the recipient's public key.
4. Recipient uses their private key to recover the session key.
5. Recipient decrypts the email.

```mermaid
flowchart TD
    A["Sender Creates Email"] --> B["Generate Session Key"]
    B --> C["Encrypt Email Content"]
    B --> D["Protect Session Key Using Recipient Public Key"]
    C --> E["Send Encrypted Email and Protected Key"]
    D --> E
    E --> F["Recipient Uses Private Key"]
    F --> G["Recover Session Key"]
    G --> H["Decrypt Email"]
```

**Advantages:**
- Protects confidential email content.
- Supports digital signatures.
- Helps detect message modification.

**Limitations:**
- Key management can be difficult.
- Both users need compatible systems.
- Email metadata may remain visible.
- Losing private keys can make messages inaccessible.

**Application:** Confidential legal, government and corporate communication.

---

# 7. TCP THREE-WAY HANDSHAKE

TCP stands for Transmission Control Protocol.

It operates at the transport layer and establishes reliable, ordered communication between endpoints.

**Important:** TCP itself does not encrypt data.

## 7.1 Why Does TCP Need a Handshake?

Before two devices exchange TCP application data, they establish a connection.

The handshake:
- Confirms both endpoints can communicate.
- Synchronizes initial sequence numbers.
- Establishes connection state.

## 7.2 Three Steps

### Step 1: SYN

Client sends a SYN packet to the server.

It contains the client's initial sequence number.

### Step 2: SYN-ACK

Server responds with:
- SYN: Server initiates its side of the connection.
- ACK: Acknowledges the client's sequence number.

### Step 3: ACK

Client acknowledges the server's sequence number.

The TCP connection is established.

### TCP Handshake Flowchart

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: SYN (Sequence Number = x)
    S->>C: SYN-ACK (Sequence = y, ACK = x+1)
    C->>S: ACK (ACK = y+1)

    Note over C,S: TCP connection established
    C->>S: Application Data
    S->>C: Application Response
```

## 7.3 Does TCP Provide Encryption?

No.

TCP provides reliable data delivery, sequencing, acknowledgements and retransmission.

It does not inherently provide:
- Confidentiality.
- Cryptographic authentication.
- Cryptographic integrity.

An attacker monitoring ordinary unencrypted TCP communication may be able to read the transmitted application data.

This is why protocols such as TLS are used above TCP.

---

# 8. TCP HANDSHAKE VS TLS HANDSHAKE

This distinction is extremely important.

**TCP handshake:** Establishes a transport connection.

**TLS handshake:** Establishes cryptographic security.

For ordinary HTTPS over TCP, both happen sequentially.

```mermaid
flowchart TD
    A["Browser Wants to Open HTTPS Website"] --> B["TCP Three-Way Handshake"]
    B --> C["TCP Connection Established"]
    C --> D["TLS ClientHello"]
    D --> E["TLS ServerHello"]
    E --> F["Key Agreement and Authentication"]
    F --> G["Traffic Keys Established"]
    G --> H["Encrypted HTTP Communication"]
```

### Real-World Example

You open your bank's website.

1. Your computer establishes a TCP connection.
2. TLS authenticates the website and establishes session keys.
3. Your browser sends login information through the protected channel.
4. The server decrypts and processes the request.
5. The response is protected and sent back.

**Limitation:** TCP headers, IP addresses and other metadata remain observable in ordinary HTTPS over TCP.

---

# 9. TLS 1.3 ENCRYPTION PROCESS

TLS 1.3 is a modern version of Transport Layer Security.

It establishes secure communication between clients and servers.

## 9.1 Step-by-Step Handshake

### Step 1: ClientHello

Browser sends:
- Supported TLS versions.
- Supported cipher suites.
- Random value.
- Key-share information.
- Supported extensions.

### Step 2: ServerHello

Server selects supported parameters and sends its key-share information.

Both sides derive shared handshake secrets.

### Step 3: Encrypted Server Messages

The server sends:
- EncryptedExtensions.
- Certificate, when certificate-based authentication is used.
- CertificateVerify.
- Finished.

### Step 4: Certificate Verification

Browser verifies:
- Certificate validity.
- Domain name.
- Certificate chain.
- Trustworthiness of the issuing certificate authority.

### Step 5: Finished

The client verifies the server's Finished message and sends its own Finished message.

### Step 6: Encrypted Application Data

Both parties use symmetric traffic keys to protect application data.

### TLS 1.3 Flowchart

```mermaid
sequenceDiagram
    participant C as Browser
    participant S as Web Server

    C->>S: ClientHello + Key Share
    S->>C: ServerHello + Key Share
    Note over C,S: Derive shared handshake secrets
    S->>C: EncryptedExtensions
    S->>C: Certificate
    S->>C: CertificateVerify
    S->>C: Finished
    Note over C,S: Client verifies server authentication
    C->>S: Finished
    Note over C,S: Secure session established
    C->>S: Encrypted Application Data
    S->>C: Encrypted Application Data
```

## 9.2 Why Does TLS Use Symmetric and Asymmetric Cryptography?

Asymmetric cryptographic mechanisms support authentication and key agreement.

Symmetric encryption is more efficient for protecting large amounts of application data.

Therefore:
- Public-key mechanisms help establish and authenticate the secure session.
- Symmetric mechanisms protect the actual communication.

## 9.3 Forward Secrecy

Forward secrecy means that compromising a long-term authentication private key should not, by itself, reveal previously recorded sessions.

Ephemeral Diffie–Hellman key agreement provides this property in the relevant TLS configurations.

**Limitation:** Compromise of endpoint traffic secrets can still expose a session.

---

# 10. SSH ENCRYPTION PROCESS

SSH is especially important for developers, Linux administrators and cloud engineers.

## 10.1 What Problem Does SSH Solve?

Imagine that your MERN application is hosted on a remote Linux server.

You want to:
- Access the server.
- Execute commands.
- Install software.
- Manage files.
- Restart applications.
- Deploy your project.

SSH provides an authenticated and encrypted communication channel for these operations.

## 10.2 SSH Architecture

SSH contains three major protocol components:

| Component | Responsibility |
|---|---|
| SSH Transport Protocol | Server authentication, encryption and integrity |
| SSH User Authentication Protocol | User authentication |
| SSH Connection Protocol | Channels for commands, forwarding and other services |

## 10.3 Step-by-Step SSH Connection

### Step 1: Client Initiates Connection

Example:

```bash
ssh username@server-ip
```

SSH normally connects over TCP port 22.

### Step 2: Version Exchange

Client and server exchange identification strings.

### Step 3: Algorithm Negotiation

They negotiate:
- Key exchange algorithm.
- Host-key algorithm.
- Encryption algorithm.
- Integrity protection algorithm.
- Compression algorithm, if used.

### Step 4: Key Exchange

Both parties perform a key exchange, commonly using ephemeral Diffie–Hellman or elliptic-curve Diffie–Hellman.

They independently derive shared secret material.

### Step 5: Server Authentication

Server proves possession of its host private key.

Client verifies the server's host key using a trusted or otherwise verified identity.

### Step 6: Session Encryption

Both sides derive session keys and establish encrypted communication.

Examples:
- AES-GCM.
- ChaCha20-Poly1305.

### Step 7: User Authentication

Two common methods:

**Password authentication:** User supplies a password through the protected connection.

**Public-key authentication:** User proves possession of a private key corresponding to a public key authorized by the server.

The private key is never transmitted.

### Step 8: Secure Remote Session

The user can execute commands through the encrypted channel.

### SSH Flowchart

```mermaid
flowchart TD
    A["SSH Client"] --> B["Connect to Server: TCP Port 22"]
    B --> C["Version Exchange"]
    C --> D["Algorithm Negotiation"]
    D --> E["Key Exchange"]
    E --> F["Server Host-Key Verification"]
    F --> G["Derive Session Keys"]
    G --> H["Encrypted SSH Transport"]
    H --> I["User Authentication"]
    I --> J["Secure Remote Session"]
    J --> K["Execute Commands / Transfer Files"]
```

## 10.4 Real-World Developer Example

Suppose your MERN-stack application is hosted on a cloud Linux server.

Connect:

```bash
ssh username@your-server-ip
```

Check processes:

```bash
ps aux
```

Navigate to your project:

```bash
cd my-mern-project
```

Install dependencies:

```bash
npm install
```

Start the application:

```bash
npm start
```

SSH protects the communication carrying these commands and their responses.

## 10.5 SSH vs HTTPS

| Feature | SSH | HTTPS |
|---|---|---|
| Main purpose | Remote administration | Secure web communication |
| Typical port | 22 | 443 |
| Authentication | Host keys and user authentication | TLS certificates |
| Encryption | Negotiated SSH algorithms | Negotiated TLS algorithms |
| File transfer | SFTP, SCP | HTTP-based transfer |
| Typical application | Remote server management | Websites and APIs |

---

# 11. REAL-WORLD APPLICATIONS OF ENCRYPTION

## 11.1 Online Banking

TLS protects communication between the browser or banking application and banking servers.

AES-GCM or another negotiated authenticated encryption algorithm can protect transmitted information.

**Limitation:** HTTPS cannot prevent fraud if the user's device or banking credentials are compromised.

## 11.2 Messaging Applications

End-to-end encryption protects message contents so that only the intended endpoints can read them.

**Limitation:** Metadata may still be visible, and compromised devices can expose messages.

## 11.3 Cloud Storage

AES-based encryption protects stored files and data transmitted to cloud services.

**Limitation:** If access credentials or encryption keys are stolen, encrypted data may be exposed.

## 11.4 Software Development

SSH allows developers to access servers and deploy applications securely.

**Limitation:** A compromised SSH private key or misconfigured server can permit unauthorized access.

## 11.5 Corporate VPN

IPsec and TLS-based VPNs protect communication between remote employees and company networks.

**Limitation:** VPN encryption does not automatically secure compromised endpoints.

## 11.6 Wireless Networks

WPA2 and WPA3 protect communication between wireless devices and access points.

**Limitation:** Weak passwords and router vulnerabilities can undermine protection.

## 11.7 Smartphone Security

Full-device encryption protects stored personal information if a smartphone is lost or stolen.

**Limitation:** Encryption cannot guarantee protection if an attacker has access to an unlocked or compromised device.

---

# 12. IMPORTANT COMPARISONS

## 12.1 Algorithm vs Protocol

| Encryption Algorithm | Encryption Protocol |
|---|---|
| Performs specific cryptographic operations | Defines communication and security procedures |
| AES | TLS |
| RSA | SSH |
| ChaCha20 | IPsec |
| Defines mathematical transformations | Coordinates algorithms, keys and authentication |

A protocol may use multiple algorithms.

Example: TLS can use ECDHE for key agreement, ECDSA for authentication and AES-GCM for application data.

## 12.2 Symmetric vs Asymmetric vs Hybrid

| Feature | Symmetric | Asymmetric | Hybrid |
|---|---|---|---|
| Keys | Shared secret | Public/private pair | Both approaches |
| Speed | Generally fast | Generally slower | Efficient overall |
| Main purpose | Bulk encryption | Key agreement, signatures and encryption schemes | Secure communication |
| Key distribution | Shared key must be secured | Public key needs authentication | Secure key establishment |
| Example | AES | RSA, ECC | TLS |

## 12.3 TCP vs TLS vs SSH

| Feature | TCP | TLS | SSH |
|---|---|---|---|
| Main role | Transport | Security protocol | Secure remote access |
| Connection establishment | Yes | Does not establish TCP | Uses TCP in typical deployments |
| Encryption | No | Yes | Yes |
| Authentication | No cryptographic authentication built in | Server authentication | Server and user authentication |
| Integrity | No cryptographic integrity built in | Yes | Yes |
| Typical use | Reliable data delivery | HTTPS | Remote administration |

## 12.4 Which Technology Is Used for Which Task?

| Requirement | Technology |
|---|---|
| Encrypt a database | AES |
| Secure a website | TLS / HTTPS |
| Remotely access Linux | SSH |
| Connect corporate networks | IPsec |
| Secure wireless communication | WPA2 / WPA3 |
| Establish shared secret | Diffie–Hellman / ECDH |
| Digital signature | RSA / ECDSA / EdDSA |
| Secure email | PGP / S/MIME |
| Protect smartphone data | Device encryption using symmetric cryptography |

---

# 13. COMPLETE OVERVIEW OF MODERN SECURE COMMUNICATION

This diagram connects encryption approaches, algorithms, protocols and their applications.

```mermaid
flowchart TD
    A["ENCRYPTION"] --> B["Historical Evolution"]
    B --> C["Classical Ciphers"]
    C --> D["Mechanical Encryption"]
    D --> E["Modern Cryptography"]

    E --> F["Types of Cryptography"]

    F --> G["Symmetric"]
    F --> H["Asymmetric"]
    F --> I["Hybrid"]

    G --> J["AES / DES / ChaCha20"]
    H --> K["RSA / ECC / Diffie-Hellman"]
    I --> L["Combination of Cryptographic Mechanisms"]

    J --> M["Encryption Protocols"]
    K --> M
    L --> M

    M --> N["TLS / HTTPS"]
    M --> O["SSH"]
    M --> P["IPsec"]
    M --> Q["WPA2 / WPA3"]
    M --> R["PGP / S/MIME"]

    N --> S["Secure Web Communication"]
    O --> T["Secure Remote Access"]
    P --> U["Secure Network Tunnels"]
    Q --> V["Secure Wireless Communication"]
    R --> W["Secure Email"]

    S --> X["Protected Digital Communication"]
    T --> X
    U --> X
    V --> X
    W --> X
```

## THE MOST IMPORTANT CONCEPTUAL CONNECTION

Remember this complete HTTPS communication sequence:

1. DNS resolves the website's domain.
2. TCP establishes a connection.
3. TLS negotiates cryptographic parameters.
4. The server authenticates itself.
5. Both parties establish session traffic keys.
6. HTTP requests and responses are protected through authenticated encryption.
7. The server processes the decrypted request and sends a protected response.

**TCP establishes the connection. TLS establishes cryptographic security. HTTPS uses HTTP over that protected connection.**