# Security

If you find a security problem in MeanFast (the installer, the update mechanism, the activation check), please **do not open a public issue**.
Use GitHub's private reporting: **Security, then "Report a vulnerability"** on this repository. Include the version, what you found and
how to reproduce it. You will get an answer within a few days.

How updates are protected: each release is signed with a private key; the app only installs updates whose signature matches the public
key built into it. Installers published here also list their SHA-256 in the release notes (`SHA256SUMS.txt`).
