# Academic Honesty Statement - Lab 4

I confirm that this Lab 4 submission is my own work for the Cryptography & Applications laboratory assignment. The implementation, build configuration, tests, benchmark scripts, evidence files, and documentation were prepared and reviewed by me before submission.

This project uses external libraries and tools, including OpenSSL, nlohmann-json, Catch2, CMake, Python, pandas, matplotlib, Apache24, OpenSSL s_client, and HashClash/fastcoll for the controlled MD5 collision demonstration. These tools are used as supporting libraries or laboratory utilities and are acknowledged in the README, report, and project documentation.

The Lab 4 implementation uses OpenSSL for SHA-2, SHA-3, SHAKE, MD5/SHA-256 verification, and X.509 certificate parsing. The SHA-256 length-extension bonus implementation was written manually in `CustomSHA256Extend.cpp`, including internal state reconstruction, SHA-256 padding generation, and compression continuation. I did not use `hashpump` for the custom implementation.

The controlled MD5 collision demonstration used HashClash/fastcoll in a local lab environment. A benign PNG prefix file was used to generate two different PNG files with the same MD5 digest. The final verification was performed using `hashtool`, `md5sum`, `sha256sum`, and file comparison evidence. This demonstration was used only to show MD5 collision weakness and does not demonstrate preimage recovery.

The TLS deployment was performed on a Windows host using Apache24. The public domain used for testing was `https://giahuy1101.kesug.com/`. TLS 1.2 and TLS 1.3 were validated with OpenSSL `s_client`, and the server presented an ECDSA certificate issued by ZeroSSL. The certificate chain was verified as publicly trusted by OpenSSL with `Verify return code: 0 (ok)`. The leaf certificate subject is `kesug.com`, and the Subject Alternative Name extension includes `*.kesug.com`, so the subdomain `giahuy1101.kesug.com` is covered by the wildcard certificate.

I used AI assistance to help with debugging, CMake configuration, documentation structure, benchmark scripting, report drafting, and explanation of cryptographic concepts. The final source code, tests, benchmark results, charts, certificate analysis evidence, MD5 collision verification evidence, length-extension evidence, CPU utilization evidence, and submitted files were reviewed and verified by me to the best of my knowledge.

I did not copy an unauthorized complete implementation from external sources. Any external references, documentation, libraries, tools, or AI assistance used during development are acknowledged in the submitted materials.

All MD5 collision and length-extension attack demonstrations were performed only in an offline, controlled, educational environment using files that I own or created for this lab. No real systems, live services, third-party targets, or unauthorized data were attacked.

The final Lab 4 documentation and high-level evidence are stored in `REPORT_5_LAB/lab4/`. The source code, CMake project, binaries, benchmark results, scripts, tests, and CPU evidence are stored in `REPORT_5_LAB/lab4/lab4/`. External libraries are stored at the root of `REPORT_5_LAB/`.

Private key files, such as `ec-private-key.pem`, `private.key`, or other `*.key` files, are not included in the final submission package. Only the certificate, configuration evidence, logs, screenshots, reports, source code, and controlled demonstration files are submitted.

I understand the submitted implementation, including the hashing suite, SHAKE output handling, X.509 certificate parsing, TLS evidence, MD5 collision verification, negative testing, unit testing, manual SHA-256 length extension, and performance evaluation.

This project is submitted for educational purposes as part of the course laboratory requirements.

## External References and Tools

| Reference / Tool            | Purpose                                                                                                            |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| OpenSSL documentation       | SHA-2, SHA-3, SHAKE, MD5/SHA-256 verification, X.509 parsing, TLS testing                                          |
| nlohmann-json documentation | JSON parsing and serialization                                                                                     |
| Catch2 documentation        | Unit testing framework                                                                                             |
| CMake documentation         | Cross-platform build configuration                                                                                 |
| Python documentation        | Benchmark automation scripts                                                                                       |
| pandas documentation        | Benchmark statistics processing                                                                                    |
| matplotlib documentation    | Benchmark plotting and charts                                                                                      |
| Apache HTTP Server documentation | Apache24 HTTPS/TLS deployment configuration                                                                                       |
| HashClash / fastcoll        | Controlled MD5 collision demonstration                                                                             |
| AI assistance               | Debugging support, documentation drafting, benchmark scripting guidance, and explanation of cryptographic concepts |

All submitted source code, tests, benchmark results, charts, evidence files, and documentation were reviewed and verified by me before submission.
