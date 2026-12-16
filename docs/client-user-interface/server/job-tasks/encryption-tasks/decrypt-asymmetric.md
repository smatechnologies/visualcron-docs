---
sidebar_label: 'Task Encryption - Decrypt (Asymmetric)'
hide_title: 'true'
---

## Task Encryption - Decrypt (Asymmetric)

The Decrypt (asymmetric) Task decrypts one or more files that the [Encrypt (asymmetric) Task](encrypt-asymmetric) encrypted with the public key of a certificate. The files are raw encrypted data, not PGP files; to decrypt PGP files, use the [PGP - Decrypt Task](pgp-decrypt). To decrypt files that were encrypted with a password, use the [Decrypt (symmetric) Task](decrypt-symmetric).

The ***Main settings***, ***Flow***, ***On error***, ***Conditions*** and ***TimeOut*** tabs are the same for every Task; see [Job - Tasks](../../job-tasks).

The ***Decrypt (asymmetric)*** tab has three sub tabs: ***Decryption settings***, ***File filter*** and ***Destination***.

### Decryption settings tab

![Decryption settings tab of the Decrypt (asymmetric) Task, with the Decryption algorithm, Input encoding, Output encoding and Certificate fields](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Encryption%20Tasks/Decrypt%20Asymmetric.png)

Enter the values that match the settings the files were encrypted with. If any of them differs, the files cannot be decrypted.

- _Decryption algorithm_: the algorithm the files were encrypted with: "RSA" (default), "DSA", "ElGamal", "Elliptic Curve Cryptography" or "Diffie-Hellman"
- _Input encoding_: how the encrypted files are read, "Binary" (default) or "Base64". Select the value that the Encrypt (asymmetric) Task had in _Output encoding_
- _Output encoding_: how the decrypted files are written, "Binary" (default) or "Base64"
- _Certificate_: the certificate that decrypts the files; see [Global - Certificates](../../global-certificates). It is required. Click the settings button next to the list to manage the certificates

:::note

The files were encrypted with the public key of a certificate, and only the matching private key can decrypt them. Select a certificate that holds its private key.

:::

### File filter tab

The ***File filter*** tab selects the files to decrypt; see [Task - File filter](../../job-tasks-file-filter).

### Destination tab

![Destination tab of the Decrypt (asymmetric) Task, with the Save to options Same file, Same folder but use file mask, and Different folder and use file mask, and the Folder and File mask fields](../../../../../static/img/Client%20User%20Interface/Main%20Menu/Server/Jobs/Job%20Tasks/Tasks/Encryption%20Tasks/Decypt%20Asymmetric%20Destination.png)

The _Save to.._ group sets where each decrypted file is written:

- _Same file_ (default): the decrypted file is written to the path of its encrypted file
- _Same folder but use file mask_: the decrypted file is written to the folder entered on the ***File filter*** tab, with the name set by _File mask_. Files found in sub folders are also written to that folder, not to their own sub folder
- _Different folder and use file mask_: the decrypted file is written to _Folder_, with the name set by _File mask_. Files from sub folders are not written to matching sub folders; they all go to this one folder
- _Folder_: the destination folder, available with _Different folder and use file mask_, where it is required. Click the folder button to select a folder. You can use Variables
- _File mask_: the name of the decrypted file, `*` by default, which keeps the name and extension of the encrypted file. To change the extension, enter a mask such as `*.txt`. It is required with both file mask options. You can use Variables

### Output

The output has one line for each decrypted file: the path of the encrypted file and the path of the decrypted file, separated by a tab. The encrypted files are not deleted.

### Related topics

- [Task Encryption - Encrypt (Asymmetric)](encrypt-asymmetric)
- [Task Encryption - Decrypt (Symmetric)](decrypt-symmetric)
- [Task Encryption - PGP Decrypt](pgp-decrypt)
- [Global - Certificates](../../global-certificates)
