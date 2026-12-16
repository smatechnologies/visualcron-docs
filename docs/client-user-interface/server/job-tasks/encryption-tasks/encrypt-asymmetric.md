---
sidebar_label: 'Task Encryption - Encrypt (Asymmetric)'
hide_title: 'true'
---

## Task Encryption - Encrypt (Asymmetric)

The Encrypt (asymmetric) Task encrypts one or more files with the public key of a certificate. Only the holder of the matching private key can decrypt the files. The encrypted files are raw encrypted data, not PGP files; to create PGP files, use the [PGP - Encrypt Task](pgp-encrypt). To encrypt with a password instead of a certificate, use the [Encrypt (symmetric) Task](encrypt-symmetric). To decrypt the files, use the [Decrypt (asymmetric) Task](decrypt-asymmetric).

The ***Main settings***, ***Flow***, ***On error***, ***Conditions*** and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

The ***Encrypt (asymmetric)*** tab has three sub tabs: ***Encryption settings***, ***File filter*** and ***Destination***.

### Encryption settings tab

![Encryption settings tab of the Encrypt (asymmetric) Task, with the Encryption algorithm, Input encoding, Output encoding and Certificate fields](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Encryption%20Tasks/Encrypt%20Asymmetric.png)

- _Encryption algorithm_: "RSA" (default), "DSA", "ElGamal", "Elliptic Curve Cryptography" or "Diffie-Hellman"
- _Input encoding_: how the source files are read, "Binary" (default) or "Base64"
- _Output encoding_: how the encrypted files are written, "Binary" (default) or "Base64". "Base64" writes the encrypted data as text
- _Certificate_: the certificate whose public key encrypts the files; see [Global - Certificates](../../global-certificates). It is required. Click the settings button next to the list to manage the certificates

:::note

Keep the algorithm and the output encoding. The Decrypt (asymmetric) Task needs the same algorithm, an _Input encoding_ equal to this Task's _Output encoding_, and a certificate that holds the private key of this certificate.

:::

### File filter tab

The ***File filter*** tab selects the files to encrypt; see [Task - File filter](../../job-tasks-file-filter).

### Destination tab

![Destination tab of the Encrypt (asymmetric) Task, with the Save to options Same file, Same folder but use file mask, and Different folder and use file mask, and the Folder and File mask fields](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Encryption%20Tasks/Encrypt%20Asymmetric%20Destination.png)

The _Save to.._ group sets where each encrypted file is written:

- _Same file_ (default): the encrypted file is written to the path of its source file
- _Same folder but use file mask_: the encrypted file is written to the folder entered on the ***File filter*** tab, with the name set by _File mask_. Files found in sub folders are also written to that folder, not to their own sub folder
- _Different folder and use file mask_: the encrypted file is written to _Folder_, with the name set by _File mask_. Files from sub folders are not written to matching sub folders; they all go to this one folder
- _Folder_: the destination folder, available with _Different folder and use file mask_, where it is required. Click the folder button to select a folder. You can use Variables
- _File mask_: the name of the encrypted file, `*` by default, which keeps the name and extension of the source file. A mask such as `*.enc` keeps the name and changes the extension to "enc". It is required with both file mask options. You can use Variables

### Output

The output has one line for each encrypted file: the path of the source file and the path of the encrypted file, separated by a tab. The source files are not deleted.

### Related topics

- [Task Encryption - Decrypt (Asymmetric)](decrypt-asymmetric)
- [Task Encryption - Encrypt (Symmetric)](encrypt-symmetric)
- [Task Encryption - PGP Encrypt](pgp-encrypt)
- [Global - Certificates](../../global-certificates)
