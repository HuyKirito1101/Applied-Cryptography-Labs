# Academic Honesty Statement

I confirm that this Lab 3 submission is my own work. The implementation was written, built, tested, benchmarked, and documented by me for the Cryptography & Applications laboratory assignment.

This project uses external libraries and tools, including Crypto++, nlohmann-json, Catch2, CMake, Python, pandas, and matplotlib. These tools are acknowledged in the README, report, checklist, and project documentation.

The current Lab 3 project does not require vcpkg during build. Crypto++ is bundled directly as platform-specific static libraries for Windows and Linux. The Windows Crypto++ library is located at `cryptopp/lib/windows/libcryptopp.a`, and the Linux Crypto++ library is located at `cryptopp/lib/linux/libcryptopp.a`.

I also used AI assistance to help with debugging, CMake configuration, build issues, documentation structure, benchmark scripting, report drafting, and explanation of cryptographic concepts. The final code, test execution, benchmark results, charts, and submitted files were reviewed and verified by me.

I understand the submitted implementation, including RSA-OAEP with SHA-256, RSA-3072 and RSA-4096 key generation, AES-256-GCM hybrid envelope encryption, optional OAEP label handling, negative testing, unit testing, manual OAEP validation, fail-closed behavior, and performance evaluation.

I did not copy an unauthorized complete implementation from external sources. Any external references, documentation, libraries, tools, or AI assistance used during development are acknowledged in the submitted materials.

This project is submitted for educational purposes as part of the course laboratory requirements. It is intended for defensive cryptography learning and not for unauthorized access, data theft, malware, evasion, or harmful activity.

## External References and Tools

The following external tools, libraries, and documentation were used or referenced during this lab:

| Reference / Tool               | Purpose                                                                                                                                         |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Crypto++ Library Documentation | RSA-OAEP, AES-GCM, SHA-256, MGF1, secure random generation                                                                                      |
| nlohmann-json Documentation    | JSON parsing and serialization for metadata and hybrid envelope handling                                                                        |
| Catch2 Documentation           | Unit testing framework                                                                                                                          |
| CMake Documentation            | Cross-platform build configuration                                                                                                              |
| Python Documentation           | Benchmark automation scripts                                                                                                                    |
| pandas Documentation           | Benchmark statistics processing                                                                                                                 |
| matplotlib Documentation       | Benchmark plotting and charts                                                                                                                   |
| AI assistance                  | Debugging support, CMake/build troubleshooting, documentation drafting, benchmark scripting guidance, and explanation of cryptographic concepts |

All submitted source code, tests, benchmark results, charts, binaries, and documentation were reviewed and verified by me before submission.
