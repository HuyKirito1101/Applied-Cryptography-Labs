# Academic Honesty Statement

**Course:** Cryptography & Applications  
**Lab:** Lab 5 — Classical Digital Signatures  
**Project / Tool:** `sigtool`  
**Language:** C++17  
**Build system:** CMake  
**Libraries:** OpenSSL EVP, Crypto++  

---

## 1. Declaration of Original Work

I declare that this Lab 5 submission represents my own academic work for the Cryptography & Applications laboratory series. The submitted project includes source code, build configuration, tests, benchmark scripts, result files, documentation, and report materials prepared for the purpose of completing the classical digital signature lab.

The implementation focuses on ECDSA-P256, ECDSA-P384, and RSA-PSS-3072. The tool supports key generation, signing, verification, self-validation tests, negative tests, unit tests, benchmark execution, and performance analysis. I understand the purpose of this lab is not only to make the program run, but also to demonstrate understanding of secure cryptographic engineering, failure handling, testing, and measurement.

I confirm that I have reviewed the submitted files and that I am responsible for the final content, technical claims, and limitations described in the submission.

---

## 2. Use of External Libraries

This project uses established cryptographic libraries instead of attempting to implement all production cryptographic algorithms from scratch.

The main external libraries are:

- **OpenSSL EVP** for production ECDSA and RSA-PSS key generation, signing, and verification.
- **Crypto++** for educational components such as hashing support in the manual RSA-PSS demonstration and modular arithmetic related work.
- **nlohmann/json** for JSON handling.
- **Catch2** for unit testing.

The use of these libraries is intentional and consistent with secure cryptographic engineering practice. Production-grade cryptographic primitives are difficult to implement safely, especially with respect to side-channel resistance, nonce generation, padding validation, and constant-time behavior. Therefore, the lab uses mature libraries for production operations while also including educational modules to explain selected lower-level mechanisms.

---

## 3. Use of AI Assistance

I openly disclose that I used AI assistance during the preparation of this lab.

AI tools were used to help with:

- Understanding and organizing the lab requirements.
- Reviewing project structure and identifying missing or weak documentation sections.
- Drafting and improving documentation such as `README.md`, `Lab5_Report.md`, checklist content, and this academic honesty statement.
- Explaining cryptographic concepts including ECDSA nonce reuse, RFC 6979 deterministic nonces, RSA-PSS padding, signature size comparison, constant-time considerations, timing side channels, and benchmark interpretation.
- Suggesting wording for security discussion and report sections.
- Helping format Markdown files and organize the submission clearly.

AI assistance was not treated as an automatic substitute for understanding. I reviewed the generated explanations, checked them against the actual source code and lab requirements, and adjusted the final text to match what the implementation actually does.

In particular, the report explicitly states limitations where appropriate. For example, the production ECDSA implementation uses OpenSSL EVP and does not manually implement RFC 6979 deterministic nonce generation. The manual RSA-PSS and modular arithmetic modules are described as educational components rather than production-grade replacements for OpenSSL.

---

## 4. Responsibility for Final Submission

Although AI assistance was used, I remain responsible for the submitted work. This includes responsibility for:

1. Ensuring that the code builds and runs on the required platforms.
2. Ensuring that the commands shown in the documentation match the implemented CLI.
3. Ensuring that test results, benchmark outputs, and chart references are accurate.
4. Ensuring that security claims are not overstated.
5. Ensuring that limitations are clearly disclosed.
6. Ensuring that borrowed library functionality is acknowledged.
7. Ensuring that the final report reflects the actual implementation.

I understand that submitting AI-generated content without review, or claiming unsupported implementation features, would be academically dishonest. Therefore, the documentation distinguishes between implemented features, educational demonstrations, and future improvements.

---

## 5. No Unauthorized Copying

I did not intentionally copy another student's submission. I did not submit another person's project as my own work.

Any external software components used in this project are standard third-party libraries or bundled dependencies used for build and cryptographic functionality. These components are acknowledged as dependencies rather than claimed as original code.

Where cryptographic standards or common algorithms are discussed, the discussion is based on standard concepts taught in cryptography and secure implementation practice. The source code is organized for this lab submission and is not presented as a novel cryptographic library.

---

## 6. Security and Ethical Use

This lab is intended for educational purposes. The implemented tool demonstrates how digital signatures can be used to protect integrity and authenticity of files or messages.

The tool and report are not intended to support malicious activity. Negative tests are included only to verify that invalid signatures, modified messages, malformed keys, and unsupported configurations are rejected safely.

The security discussion includes topics such as nonce reuse, timing attacks, side-channel risks, and fault injection risks to demonstrate awareness of implementation dangers. No exploit demonstration is included or required.

---

## 7. Limitations Acknowledged

I acknowledge the following limitations of the Lab 5 implementation:

- ECDSA production signing is delegated to OpenSSL EVP; deterministic RFC 6979 ECDSA is discussed but not manually implemented.
- Manual RSA-PSS and modular arithmetic components are educational and not production-grade cryptographic backends.
- Elliptic curve point arithmetic is not manually implemented.
- Benchmarking provides useful performance measurements but is not a formal side-channel analysis.
- Memory usage is file-buffer based and can be improved with streaming input for very large files.
- Results may vary depending on operating system, compiler, OpenSSL build, CPU, and system load.

These limitations are disclosed in the report and README to avoid overstating the scope of the implementation.

---

