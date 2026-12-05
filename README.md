# CFC Security Inc (PH) & CFD Security Inc — Certificates & Profiles

Official repository for **CFC Security Inc (Philippines)** and **CFD Security Inc** configuration profiles and public certificate bundles.

---

## 📦 Included Files

| File Name | Type | Status | Private Key | Password | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CFC_Security_PH_VERIFIED.mobileconfig` | Apple Configuration Profile | **Signed & Verified** (`cfcsecurity.duckdns.org`) | None | None | Verified iOS/iPadOS profile with green Apple verification checkmark. |
| `CFC_Security_PH.p12` | PKCS#12 Certificate | Self-Signed (`C=PH`) | Included (Owner Only) | *(Empty)* | Local identity & signing certificate for CFC Security Inc (Philippines). |
| `CFD_Security_Inc_PublicOnly.p12` | PKCS#12 Certificate | Self-Signed (Public Only) | **Stripped (`False`)** | *(Empty)* | Safe-to-share public `.p12` container for testing and inspection. |
| `CFD_Security_Inc_PublicOnly.cer` | X.509 Public Certificate | Self-Signed (Public Only) | None | None | Standalone public certificate for **CFD Security Inc**. |

---

## 📲 How to Install `.mobileconfig` on iOS / iPadOS

1. Open **Safari** on your iPhone or iPad and download **`CFC_Security_PH_VERIFIED.mobileconfig`**.
2. Tap **Allow** when prompted to download the configuration profile.
3. Open **Settings → General → VPN & Device Management**.
4. Under *Downloaded Profile*, tap **CFC Security Inc (PH)**.
5. Confirm the green **Verified** checkmark (`Signed by cfcsecurity.duckdns.org`), tap **Install** in the top-right corner, and enter your device passcode.

> **Optional (For Local HTTPS / Root CA Trust):**  
> If you are connecting to local HTTPS services signed by this Root CA, go to **Settings → General → About → Certificate Trust Settings** and toggle **ON** full trust for **CFC Security Inc (PH)**.

---

## ⚠️ Important Notes on iOS Sideloading

* **Public `.p12` files cannot sideload `.ipa` apps on non-jailbroken iOS devices.** Apple requires both an Apple-issued `.p12` certificate and a device-specific `.mobileprovision` signed by Apple's root key.
* To sideload `.ipa` files onto a standard iPhone or iPad using a free Apple ID, use tools such as **Sideloadly**, **AltStore**, or **SideStore**.
* `CFD_Security_Inc_PublicOnly.p12` has its private key intentionally stripped (`HasPrivateKey: False`) so it can be shared publicly without security risks.

---

## 🛡️ Security & Verification

* **Verified Domain:** `cfcsecurity.duckdns.org` (Issued via Let's Encrypt)
* **Organization:** CFC Security Inc — Cainta, Rizal, Philippines (`C=PH`)
* **Checksum / Integrity:** Never trust modified `.mobileconfig` files that fail signature verification on iOS.
