# 🔐 Secure Big Data Storage & Envelope Encryption Engine (HDFS + KMS Architecture)

[![Python 3.11+](https://shields.io)](https://python.org)
[![Cryptography](https://shields.io)](https://cryptography.io)
[![Compliance](https://shields.io)](#regulatory--compliance-mapping)

A production-inspired simulation of **Distributed Big Data Encryption at Rest** modeled on **Apache HDFS Encryption Zones** and an **Enterprise Key Management Server (KMS)**. Built to secure large-scale **genomic cohort datasets** (inspired by the [NIST NCCoE Privacy-Preserving Federated Learning (PPFL) Testbed](https://nist.gov)) using **Two-Tier Envelope Encryption**, **Role-Based Key Access Control (RBAC)**, and **Cryptographic Erasure**.

---

## 🏗️ System Architecture

```text
+-------------------------------------------------------------------+
|                     Authorized Analytics Client                   |
|  1. Requests EDEK unwrap from KMS (authenticated via RBAC role)   |
|  2. Decrypts & verifies block integrity in volatile memory (GCM)  |
+-----------------------------+-------------------------------------+
                              |
              +---------------+---------------+
              | (TLS / Mutual Auth)           | (Block I/O)
              v                               v
+---------------------------+   +-----------------------------------+
|      Enterprise KMS       |   |    Distributed Storage (HDFS)     |
|  - Master Zone KEKs       |   |  - Encryption Zone: /ez_genomic   |
|  - AES-256 Key Wrapping   |   |  - 2MB Chunked Ciphertext Blocks  |
|  - RBAC Policy Engine     |   |  - Stores ONLY Ciphertext + EDEK  |
|  - Immutable Audit Logs   |   |  - Zero Plaintext on Disk         |
+---------------------------+   +-----------------------------------+

Key Durability & Disaster Recovery: 
While Cryptographic Erasure enables intentional compliance deletion, accidental key loss is prevented in production via HSM multi-region key replication, M-of-N Shamir’s Secret Sharing for root key escrow, and a 30-day KMS PendingDeletion cooling-off period before permanent KEK zeroization.
