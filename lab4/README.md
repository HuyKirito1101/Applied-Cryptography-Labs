# Lab 4 - Hashing, PKI, and Practical Attacks

## 1. Overview

This project implements the Lab 4 requirements for the Cryptography & Applications course. The tool is a C++17 command-line application named `hashtool`.

Lab 4 covers modern hash functions, SHAKE XOFs, Known Answer Tests, streamed file hashing, raw/hex output, X.509 certificate parsing, TLS deployment evidence, controlled MD5 collision verification, SHA-256 length-extension attack demonstration, manual SHA-256 length-extension implementation, and performance benchmarking on Windows and Linux.

The implementation uses **OpenSSL** for SHA-2, SHA-3, SHAKE, MD5/SHA-256 verification, X.509 parsing, and TLS-related operations. The SHA-256 length-extension attack is implemented manually in `CustomSHA256Extend.cpp` and does not use `hashpump`.

## 2. Project Layout

### Final Folder Layout Used for Submission

The final Lab 4 submission uses the following folder organization:

```text
REPORT_5_LAB/
├── openssl/
├── nlohmann/
├── catch2/
├── cryptopp/
└── lab4/
    ├── ACADEMIC_HONESTY.md
    ├── LAB4_REPORT.md
    ├── README.md
    ├── SELF_GRADE_CHECKLIST.md
    ├── length_extension_evidence/
    ├── md5_collision_evidence/
    ├── pki_tls_evidence/
    └── lab4/
        ├── CMakeLists.txt
        ├── main.cpp
        ├── *.cpp / *.hpp
        ├── test_vectors.json
        ├── bin/
        ├── build/
        ├── build_linux/
        ├── cpu_evidence/
        ├── results/
        ├── scripts/
        └── tests/
```

The documentation and high-level evidence folders are stored in `REPORT_5_LAB/lab4/`.

The source code, CMake project, binaries, benchmark results, scripts, tests, and CPU evidence are stored in `REPORT_5_LAB/lab4/lab4/`.

External libraries are stored at the root of `REPORT_5_LAB/`, including OpenSSL, nlohmann-json, Catch2, and Crypto++ for other labs. Lab 4 itself uses OpenSSL for hashing, X.509 parsing, and digest verification.

Private key files such as `ec-private-key.pem`, `private.key`, or other `*.key` files are used only on the Apache24 server and are not included in the final submission package.


Expected binary locations:

```text
REPORT_5_LAB/lab4/lab4/bin/windows/hashtool.exe
REPORT_5_LAB/lab4/lab4/bin/linux/hashtool
```

## 3. Dependencies




Minimum / expected versions:

| Tool | Version / Note |
|---|---|
| CMake | 3.16 or newer |
| C++ | C++17 |
| OpenSSL | Bundled OpenSSL on Windows; system OpenSSL with `libssl-dev` on Linux |
| Python | Python 3.x |
| pandas | Required for benchmark statistics |
| matplotlib | Required for benchmark plots |
| Catch2 | Single-header Catch2 |
| nlohmann-json | Single-header JSON library |

Expected bundled OpenSSL files:

```text
REPORT_5_LAB/openssl/bin/openssl.exe
REPORT_5_LAB/openssl/include/openssl/x509.h
REPORT_5_LAB/openssl/lib64/libcrypto.a
REPORT_5_LAB/openssl/lib64/libssl.a
REPORT_5_LAB/openssl/ssl/openssl.cnf
```

### Linux

```bash
sudo apt update
sudo apt install -y build-essential cmake openssl libssl-dev python3 python3-pandas python3-matplotlib sysstat
```

## 4. Build Instructions

### Windows MinGW64

```powershell
cd D:\Documents\DAIHOC\MMUD\REPORT_5_LAB\lab4\lab4
Remove-Item -Recurse -Force build -ErrorAction SilentlyContinue
cmake -S . -B build -G "MinGW Makefiles"
cmake --build build
cd build
ctest --verbose
```

### Linux

```bash
cd ~/Desktop/REPORT_5_LAB/lab4/lab4
rm -rf build_linux
cmake -S . -B build_linux
cmake --build build_linux -j$(nproc)
cd build_linux
ctest --verbose
```

Expected CTest tests:

```text
help_test
kat_tests
negative_tests
unit_tests
```

## 5. CLI Usage

```bash
./hashtool --help
./hashtool --algo sha256 --in file.bin
./hashtool --algo sha256 --text "abc"
./hashtool --algo sha512 --in large.iso --stream
./hashtool --algo shake256 --outlen 64 --in file.bin
./hashtool --algo sha256 --in abc.txt --out digest.bin --format raw
```

The default output format is lowercase hexadecimal text printed to the console. Raw output requires `--out`.

## 6. Supported Algorithms

| Family | Algorithms |
|---|---|
| SHA-2 | SHA-224, SHA-256, SHA-384, SHA-512 |
| SHA-3 | SHA3-224, SHA3-256, SHA3-384, SHA3-512 |
| SHAKE | SHAKE128, SHAKE256 with variable output length |

## 7. Known Answer Tests

```bash
./hashtool --kat ../test_vectors.json
```

The KAT runner prints PASS/FAIL for each vector and a final summary. It covers SHA-2, SHA-3, and SHAKE vectors.

## 8. Negative Tests

```bash
./hashtool --negative-tests
```

Negative tests cover unsupported algorithm identifiers, missing input files, invalid SHAKE output length, raw output without an output file, malformed certificate input, and non-colliding MD5 file pairs. The tool fails closed and does not crash.

## 9. X.509 Certificate Analysis

```bash
./hashtool --cert --in test_cert.pem --out cert_report.json
./hashtool --cert --in server.crt --issuer server.crt --out cert_report_tls.json
```

Extracted fields include subject, issuer, serial number, version, validity period, public key algorithm and parameters, signature algorithm, key usage, SANs, SHA-1 and SHA-256 fingerprints, signature verification status, and TBS integrity status.

## 10. TLS Deployment Evidence

HTTPS was configured on a Windows host using Apache24 for the public domain:

```text
https://giahuy1101.kesug.com/
```

TLS validation was performed using OpenSSL as an external TLS client. The server presents an ECDSA certificate issued by ZeroSSL. The leaf certificate has `CN=kesug.com`, and the Subject Alternative Name extension includes both `kesug.com` and `*.kesug.com`; therefore, `giahuy1101.kesug.com` is valid under the wildcard SAN `*.kesug.com`.

Evidence is stored in:

```text
pki_tls_evidence/
```

Expected evidence files:

```text
apache_config_snippet.txt
apache_config_test_log.txt
browser_https_lock.png
browser_certificate_detail.png
zerossl_certificate_active.png
openssl_x509_leaf_certificate.png
zerossl_chain_log.txt
tls12_log.txt
tls13_log.txt
```

Apache24 TLS configuration snippet:

```apache
Listen 443

SSLPassPhraseDialog builtin
SSLSessionCache "shmcb:${SRVROOT}/logs/ssl_scache(512000)"
SSLSessionCacheTimeout 300

SSLProtocol -all +TLSv1.2 +TLSv1.3

# TLS 1.2 cipher suites for ECDSA certificate
SSLCipherSuite SSL ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-ECDSA-CHACHA20-POLY1305

# TLS 1.3 cipher suites
SSLCipherSuite TLSv1.3 TLS_AES_256_GCM_SHA384:TLS_AES_128_GCM_SHA256:TLS_CHACHA20_POLY1305_SHA256

SSLHonorCipherOrder off

<VirtualHost *:443>
    DocumentRoot "${SRVROOT}/htdocs"
    ServerName giahuy1101.kesug.com
    ServerAdmin you@example.com

    SSLEngine on

    SSLCertificateFile "${SRVROOT}/conf/ssl/certificate.crt"
    SSLCertificateKeyFile "${SRVROOT}/conf/ssl/ec-private-key.pem"
    SSLCertificateChainFile "${SRVROOT}/conf/ssl/ca_bundle.crt"

    <Directory "${SRVROOT}/htdocs">
        Options Indexes Includes FollowSymLinks
        AllowOverride AuthConfig Limit FileInfo
        Require all granted
    </Directory>

    CustomLog "${SRVROOT}/logs/ssl_request.log" "%t %h %{SSL_PROTOCOL}x %{SSL_CIPHER}x \"%r\" %b"
    ErrorLog "${SRVROOT}/logs/error_log"
    TransferLog "${SRVROOT}/logs/access_log"
</VirtualHost>
```

Apache config validation:

```cmd
C:\Apache24\bin\httpd.exe -t
```

Expected result:

```text
Syntax OK
```

TLS 1.2 validation:

```cmd
openssl s_client -connect giahuy1101.kesug.com:443 -servername giahuy1101.kesug.com -tls1_2 -showcerts
```

TLS 1.3 validation:

```cmd
openssl s_client -connect giahuy1101.kesug.com:443 -servername giahuy1101.kesug.com -tls1_3 -showcerts
```

Expected TLS validation result:

```text
Verify return code: 0 (ok)
```

The trust chain observed in the evidence is:

```text
Leaf certificate: kesug.com / *.kesug.com
Issuer / intermediate CA: ZeroSSL ECC DV SSL CA 2
Root / trust anchor path: Sectigo Public Server Authentication Root E46 / trusted CA store
```

Private key files such as `ec-private-key.pem`, `private.key`, or other `*.key` files must not be included in the final submission package.

## 11. MD5 Collision Verification

```bash
./hashtool --md5-collision --file1 collision1.png --file2 collision2.png
```

Expected successful properties:

- Files differ at the byte level
- MD5 digests match
- SHA-256 digests differ
- Tool prints `[+] MD5 collision confirmed.`

Recommended evidence folder:

```text
md5_collision_evidence/
├── collision1.png
├── collision2.png
├── md5sum_log.txt
├── sha256sum_log.txt
├── file_type_log.txt
└── md5_collision_verify_log.txt
```

## 12. Length-Extension Attack

```bash
./hashtool --length-extension-demo
./hashtool --length-extension-demo > length_extension_demo_log.txt 2>&1
```

The demo prints the original message, original MAC, assumed key length, SHA-256 glue padding, forged message, forged MAC, server verification, and HMAC mitigation. The implementation is manual in `CustomSHA256Extend.cpp`.

## 13. Performance Benchmarks
The CLI option `hashtool --benchmark` is intended only as a quick local benchmark. The official repeated benchmark evidence is generated by the Python scripts, which perform 30 runs and produce CSV statistics and plots.
### Windows

```powershell
python scripts\run_windows_hash_benchmarks.py
python scripts\analyze_hash_benchmark_stats.py
python scripts\plot_hash_benchmark.py --os windows --split-by-size
```

### Linux

```bash
python3 scripts/run_linux_hash_benchmarks.py
python3 scripts/analyze_hash_benchmark_stats.py
python3 scripts/plot_hash_benchmark.py --os linux --split-by-size
```

### OS comparison

```bash
python3 scripts/plot_os_comparison.py
```

Expected results:

```text
results/windows_runs/*.csv
results/linux_runs/*.csv
results/windows_hash_benchmark_stats.csv
results/linux_hash_benchmark_stats.csv
results/charts/*.png
```


## 14. CPU Utilization Evidence

CPU utilization evidence is stored in:

```text
lab4/lab4/cpu_evidence/
```


## 15. Known Limitations

* 1 GiB benchmarks are optional and may be skipped if not feasible.
* Linux benchmark numbers may be affected by VM overhead.
* The submitted benchmark evidence uses streaming I/O. Memory-mapped I/O is discussed as an alternative approach but is not implemented as a separate benchmark mode in this submission.
* The TLS evidence uses Apache24 on Windows with a public ZeroSSL-issued ECDSA certificate for `giahuy1101.kesug.com`. The leaf certificate is a wildcard certificate for `*.kesug.com`, which covers the deployed subdomain.
* Private key files such as `ec-private-key.pem`, `private.key`, or other `*.key` files are not included in the final submission package.
* MD5 chosen-prefix collision generation can be slow. The tool supports verification of prepared collision files.
