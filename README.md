# CFD Security Inc

Public certificate release for **CFD Security Inc**.

---

## 📦 Included Files

| File Name | Format | Private Key | Password | Status |
| :--- | :--- | :--- | :--- | :--- |
| `CFD_Security_Inc_PublicOnly.p12` | PKCS#12 (`.p12`) | **None (`False`)** | *(Empty)* | Unsigned / Unverified (Public Key Only) |
| `CFD_Security_Inc_PublicOnly.cer` | X.509 Certificate (`.cer`) | **None (`False`)** | None | Unsigned / Unverified (Public Key Only) |

---

## 🔍 Certificate Details

* **Common Name (CN):** `CFD Security Inc`
* **Organization (O):** `CFD Security Inc`
* **Signature Status:** Self-Signed (Unsigned / Unverified)
* **Private Key:** Stripped (`HasPrivateKey: False` — safe for public distribution)
* **Validity:** 1 Year (December 2026 – December 2027)

---

## ⚠️ Important Notes

* **Safe to Share:** Both files contain **only the public certificate** (`HasPrivateKey: False`), making them safe to upload and share publicly for testing or inspection.
* **iOS Sideloading:** Stock (non-jailbroken) iOS/iPadOS devices require an Apple-issued `.p12` and `.mobileprovision` cryptographically signed by Apple's root key. Public-only certificates cannot sign or sideload `.ipa` apps onto standard iOS devices.
