# Secret Anti‑Stress Mode — Zama FHEVM

A privacy‑preserving dApp that turns raw biometrics into a **single yes/no flag** on‑chain. The user encrypts their **heart rate (BPM)** and **stress minutes** from a wearable; the smart contract returns only:

* `1` — **Break is MANDATORY**
* `0` — **Break is OPTIONAL**

No biometrics are revealed. Only a boolean decision can be decrypted.

> **Network:** Sepolia
> **Deployed contract:** `0x3b24f1b56e1d63b15de9907790cda6980178a431`

---

## ✨ Features

* **Encrypted inputs**: BPM and stress‑minutes are submitted as FHE ciphertexts.
* **Binary decision only**: contract emits just a yes/no flag, never raw numbers.
* **Two modes**:

  * **Private** — only the caller can decrypt their flag (`userDecrypt` via EIP‑712).
  * **Public** — anyone can decrypt the flag (`publicDecrypt`) while biometrics remain private.
* **Owner‑configurable policy**: thresholds for BPM and Stress + logic **OR/AND**.
* **Official Zama stack** only: Solidity `@fhevm/solidity/lib/FHE.sol` + Relayer SDK `@zama-fhe/relayer-sdk`.
* **No FHE in view**: getters return handles, not plaintext values.

---

## 🧱 Architecture

### Smart Contract

* **File:** `contracts/AntiStressMode.sol`
* **Key functions**

  * `checkStressPrivate(externalEuint16 bpm, externalEuint16 stress, bytes proof)` → `ebool`
  * `checkStressPublic(externalEuint16 bpm, externalEuint16 stress, bytes proof)` → `ebool`
  * `getMyLastDecisionHandle()` → `bytes32`
  * Owner: `setPolicy(uint16 bpmThr, uint16 stressThr, uint8 mode)` (0=OR, 1=AND), `setDefaultPolicy()`
* **ACL**: `FHE.allowThis(...)` for internal reuse, `FHE.allow(..., msg.sender)` for per‑user decryption; `FHE.makePubliclyDecryptable(...)` in Public mode.

### Frontend

* **File:** `frontend/public/index.html`
* **Wallet:** MetaMask (EIP‑1193 via Ethers v6)
* **Relayer SDK:** `createInstance(SepoliaConfig)`, `createEncryptedInput(...)`, `userDecrypt(...)`/`publicDecrypt(...)`
* **UI**: clean two‑card layout — **My Check** (top) and **Policy** (bottom)

---

## 📁 Project Structure

```
├─ contracts/
│  └─ AntiStressMode.sol
├─ scripts/
│  └─ (optional) deploy scripts
└─ frontend/
   └─ public/
      └─ index.html
```

---

## 🚀 Run the Frontend

> No build step required — serve as static files.

```bash
# 1) Clone your repo
git clone <YOUR_REPO_URL> anti-stress-mode
cd anti-stress-mode

# 2) Serve the public folder (choose one)
# Using npx serve
npx serve frontend/public
# Or Python
python3 -m http.server -d frontend/public 8080
```

Open the shown URL, click **Connect Wallet** (Sepolia), enter BPM & stress minutes, then:

* **Encrypt & Check** → contract call
* **Get My Last Flag** → decrypt your latest flag
* Toggle **Private/Public** mode as needed

---

## 🧩 Usage

### Owner

1. Connect with the **deployer/owner** wallet.
2. In **Policy** card:

   * Set thresholds via **Set Policy** (e.g., `BPM ≥ 100`, `Stress ≥ 15`, `mode = OR`).
   * Or press **Default** once to initialize sensible defaults.

> ⚠ If policy is not set (both thresholds are 0) the contract reverts. Initialize it once as owner.

### Participant

1. Connect MetaMask on **Sepolia**.
2. Enter your **BPM** and **Stress minutes**.
3. Click **Encrypt & Check**.
4. In **Private** mode, approve the EIP‑712 signature when decrypting your flag.

---

## 🔐 Privacy Notes

* Raw biometrics never appear on‑chain; only an **encrypted boolean** is produced.
* In **Private** mode, only the caller gets decryption rights.
* In **Public** mode, the boolean is marked `makePubliclyDecryptable` for dashboards.
* Views return **handles** (`bytes32`) — never plaintext.

---

## 🧪 Troubleshooting

* **CALL\_EXCEPTION / revert**: the owner likely hasn’t set a policy. Use **Default** or **Set Policy**.
* **Wrong network**: switch MetaMask to **Sepolia**.
* **Decryption fails**: in Private mode you must approve an EIP‑712 signature for `userDecrypt`.

---

## 📥 Download

* **ZIP (main branch):** `https://github.com/<your-org>/<your-repo>/archive/refs/heads/main.zip`
* Or click **Code → Download ZIP** on GitHub after you push this project.

---

## 📚 References

* Zama Protocol — FHEVM Solidity & Relayer SDK guides
* Ethers v6 — MetaMask EIP‑1193 provider

---

## 📝 License

MIT © You
