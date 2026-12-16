# OWASP Juice Shop – NFT Takeover

**Challenge:** NFT Takeover & Coding Challenge  
**Category:** Sensitive Data Exposure (Web3 / Blockchain)  
**Severity:** Critical  
**Status:** Successfully Solved  
**Target:** `http://127.0.0.1:3000/#/juicy-nft`  
**Smart Contract:** `JuiceShopSBT.sol`  
**Tools:** Kali Linux, Browser Developer Tools, BIP39 Mnemonic Converter

[📄 View / Download Full VAPT Report (PDF)](./NFT-Takeover-Report.pdf)

---

## 1. Assessment Overview

The NFT Takeover challenge demonstrates the security risks associated with exposing cryptocurrency wallet recovery phrases and implementing predictable token ID generation in smart contracts.

The assessment involved two parts:

- Identifying an exposed BIP39 mnemonic phrase in publicly accessible customer feedback.
- Analyzing the smart contract's sequential token ID generation and completing the associated coding challenge.

## 2. Executive Summary

During the assessment, a BIP39 mnemonic phrase was discovered in publicly accessible customer feedback on the About Us page.

The exposed recovery phrase could be used to derive the associated Ethereum wallet's private key through the standard Ethereum derivation path. This enabled authentication to the Juice Shop NFT portal and demonstrated the consequences of exposing wallet recovery credentials.

The coding challenge also revealed that the smart contract used a sequential counter to generate token IDs. This makes token IDs predictable and can expose applications to manipulation when minting workflows rely on their unpredictability.

The challenge was successfully completed, including the associated Find It and Fix It coding tasks.

## 3. Assessment Objectives

- Identify exposed cryptocurrency wallet recovery credentials.
- Understand how a BIP39 mnemonic can be used to derive an Ethereum wallet.
- Demonstrate the security impact of compromised wallet credentials.
- Identify predictable token ID generation in the smart contract.
- Complete the associated secure-code replacement challenge.

## 4. Testing Methodology

### Part A: OSINT and Wallet Takeover

1. Navigated to the About Us page (`/#/about`).
2. Examined the publicly accessible Customer Feedback section.
3. Identified a review containing a 12-word BIP39 mnemonic phrase.
4. Used a BIP39 mnemonic conversion tool with the Ethereum derivation path:

   `m/44'/60'/0'/0/0`

5. Derived the associated Ethereum wallet credentials in the controlled lab environment.
6. Used the derived private key to authenticate to the NFT portal (`/#/juicy-nft`).
7. Successfully demonstrated control over the wallet containing the official Soul Bound Token.

**Security precaution:** The actual mnemonic and derived private key have been intentionally redacted from this public report.

### Part B: Smart Contract Coding Challenge

**Find It:**

1. Opened the associated smart contract coding challenge.
2. Analyzed the `JuiceShopSBT.sol` contract.
3. Identified sequential token ID generation through the counter increment operation:

   `_tokenIdCounter.increment();`

4. Recognized that sequential identifiers are predictable and should not be relied upon as security-sensitive unpredictable values.

**Fix It:**

1. Selected the proposed replacement using `keccak256` and contextual input data.
2. Completed the Fix It coding challenge.
3. Verified successful completion through the challenge interface.

Example replacement from the challenge:

`uint256 tokenId = uint256(keccak256(abi.encodePacked(block.timestamp, to, uri)));`

**Implementation note:** Hashing public values such as timestamps, recipient addresses, and token URIs does not guarantee unpredictability. Production contracts should use an appropriate unique nonce or counter for uniqueness and a secure randomness mechanism, such as Chainlink VRF, when unpredictable values are genuinely required.

## 5. Technical Details

| Parameter | Observation |
|---|---|
| Exposed information | BIP39 mnemonic phrase |
| Exposure location | Customer Feedback section |
| Wallet network | Ethereum |
| Derivation standard | BIP44 |
| Derivation path | `m/44'/60'/0'/0/0` |
| Target wallet | Redacted in public report |
| Private key | Redacted in public report |
| Smart contract | `JuiceShopSBT.sol` |
| Contract issue | Predictable sequential token IDs |
| CWE reference | CWE-340 – Generation of Predictable Numbers or Identifiers |

## 6. Security Impact

- **Wallet Takeover:** Anyone obtaining the recovery phrase can derive the wallet's private key and gain control of its assets.
- **Asset Theft:** Attackers may transfer cryptocurrency, NFTs, or other assets controlled by the compromised wallet.
- **Privacy Exposure:** Wallet activity, holdings, and transaction history may become accessible.
- **Predictable Identifiers:** Sequential token IDs can expose minting order and may facilitate attacks against workflows that incorrectly depend on identifier unpredictability.
- **Reputational Damage:** Exposure of wallet credentials can undermine user trust in the application and its Web3 functionality.

## 7. Root Cause Analysis

### Sensitive Data Exposure

- A recovery phrase was published in user-generated content.
- The application did not detect or prevent the disclosure of sensitive wallet credentials.
- Users were not sufficiently protected against accidental publication of cryptographic secrets.

### Smart Contract Design

- Sequential token ID generation was used.
- Token identifiers were predictable.
- The implementation did not adequately distinguish uniqueness from unpredictability.

## 8. Recommended Remediation

### 8.1 Protect Cryptographic Secrets

- Never request or store users' seed phrases or private keys in application databases.
- Warn users not to share recovery phrases in reviews, feedback, or public forms.
- Scan user-generated content for suspected cryptographic secrets and prevent publication where appropriate.
- Treat detected wallet secrets as compromised and advise users to migrate assets to a newly generated wallet.

### 8.2 Improve Wallet Authentication

- Avoid direct private-key input into web application forms.
- Integrate established wallet connection mechanisms such as MetaMask or WalletConnect.
- Use secure transaction signing and verification workflows.

### 8.3 Improve Smart Contract Design

- Use a unique nonce or counter to ensure token ID uniqueness.
- Do not assume that hashing public inputs provides secure randomness.
- Use a verifiable randomness mechanism such as Chainlink VRF when unpredictable values are required.
- Validate minting logic against front-running, replay, and transaction-ordering risks.
- Conduct smart contract security reviews and automated testing before deployment.

### 8.4 Improve User Awareness

- Educate users about the importance of protecting seed phrases and private keys.
- Clearly explain that anyone possessing a recovery phrase can control the associated wallet.
- Never request recovery phrases through customer support or feedback forms.

## 9. Proof of Concept (PoC) – Evidence

The following screenshots document the controlled lab assessment:

| Screenshot | Description |
|---|---|
| Screenshot 1 | Customer Feedback section showing the exposed mnemonic (sensitive words redacted). |
| Screenshot 2 | BIP39 conversion process with sensitive credentials hidden. |
| Screenshot 3 | NFT portal authentication demonstration with private key hidden. |
| Screenshot 4 | NFT Takeover challenge completion notification. |
| Screenshot 5 | Scoreboard showing successful challenge completion. |
| Screenshot 6 | Find It coding challenge identifying sequential token ID generation. |
| Screenshot 7 | Fix It coding challenge showing the selected replacement implementation. |

**Evidence Directory:** `./Screenshots/`

## 10. Conclusion

The NFT Takeover challenge was successfully completed by identifying an exposed BIP39 mnemonic phrase, demonstrating the resulting Ethereum wallet compromise in the controlled lab environment, and completing the smart contract Find It and Fix It coding tasks.

This assessment highlights the importance of protecting cryptographic secrets, implementing secure wallet authentication, and designing smart contracts that correctly handle token uniqueness and unpredictability.

The findings demonstrate how a seemingly simple disclosure in user-generated content can lead to complete wallet compromise.

## 11. Disclaimer

This assessment was performed exclusively within the intentionally vulnerable OWASP Juice Shop training environment for educational and cybersecurity learning purposes.

All testing activities were conducted in a controlled lab environment. Sensitive credentials and cryptographic information have been redacted from this public documentation.
