# BantayProyekto: Anti-Corruption System for DPWH Projects

## Executive Summary

**BantayProyekto** is a blockchain and AI-powered software system designed to combat systemic corruption in Philippine Department of Public Works and Highways (DPWH) projects. The system leverages geo-tagged media, artificial intelligence, and blockchain technology to ensure transparency and accountability while preventing falsified progress reports, misallocated funds, and substandard construction.

By enforcing strict equipment protocols, independent oversight, and tamper-proof data storage, BantayProyekto aims to restore public trust in infrastructure development.

---

## Problem Statement

The DPWH faces endemic corruption that manifests through:

- **Falsified Progress Reports**: District engineers and contractors manipulate documentation to hide actual project status
- **Misallocated Funds**: Widespread kickbacks ranging from 10-30% of project costs
- **Substandard Construction**: Ghost projects and poor infrastructure quality
- **Limited Oversight**: Existing mechanisms lack independence and are vulnerable to political interference

Recent Senate hearings (September 2025) revealed that corruption siphons 60-70% of flood control funds, with only 30-40% reaching actual construction. Over the past 15 years, approximately **₱1 trillion of the ₱2 trillion** allocated for flood control may have been lost to corruption.

---

## Proposed Solution

### System Overview

BantayProyekto integrates four core components:

1. **Geo-tagged Media Capture**: Tamper-proof documentation using restricted cameras and drones
2. **Artificial Intelligence**: Automated detection of tampering and progress inconsistencies
3. **Blockchain Technology**: Immutable records preventing retroactive data manipulation
4. **Independent Oversight**: Multi-stakeholder governance ensuring impartial monitoring

### Key Features

#### 3.2.1 Geo-tagged Media Capture

**Restricted Equipment:**
- **Industrial Cameras**: Nikon Z6 II or equivalent with embedded GPS modules
  - Locked settings prevent disabling geo-tagging or altering timestamps
  - Pre-registered with unique device IDs
  - Media capture enabled only within 50 meters of project GPS coordinates

- **Professional Drones**: DJI Mavic 3 Enterprise or equivalent
  - Fixed GPS and geo-fencing capabilities
  - Restricted to operate only within predefined project coordinates
  - Hardware-level encryption, no user-accessible GPS manipulation

- **Additional Equipment**:
  - Secure ruggedized tablets with locked-down OS
  - Biometric scanners (fingerprint/facial recognition)
  - Portable power banks for remote sites

**Process:**
- Engineers select project and receive GPS coordinates
- App verifies device location before enabling media capture
- Photos/videos automatically tagged with GPS, timestamp, and device ID

#### 3.2.2 Artificial Intelligence Analysis

- **Image/Video Tampering Detection**: CNN models identify edited images, recycled media, and inconsistencies
- **Progress Verification**: AI compares uploads against project milestones to flag discrepancies
- **Behavioral Monitoring**: Detects suspicious patterns (repeated identical uploads, irregular timing)
- **Continuous Learning**: Models adapt to emerging tampering techniques

#### 3.2.3 Blockchain Integration

- **Permissioned Blockchain**: Hyperledger Fabric stores hashed media files and metadata
- **Cryptographic Signing**: Each upload is timestamped and cryptographically signed for audit trails
- **Smart Contracts**: Automate verification processes (media-to-milestone matching)
- **Decentralized Nodes**: Hosted by independent stakeholders to prevent government control
- **Benefits**:
  - Prevents retroactive data manipulation
  - Transparent access for authorized stakeholders
  - Complete historical audit trail

#### 3.2.4 Independent Oversight

**Oversight Committee Structure:**
- **Government Agencies**: Commission on Audit (COA), DBM, Office of the Ombudsman
- **Private Sector**: Philippine Constructors Association, transparency-focused NGOs
- **Civil Society**: Citizen watchdog groups, academic institutions

**Responsibilities:**
- Monitor AI-generated alerts and investigate flagged issues
- Audit blockchain records for compliance
- Approve and distribute restricted equipment

**Safeguards:**
- Committee members vetted for conflicts of interest
- Decisions require consensus to prevent unilateral influence
- Public dashboards provide anonymized project data

### Technical Architecture

```
Frontend:     BantayProyekto mobile app (iOS/Android) on secure tablets
Backend:      Cloud-based servers for AI processing
Blockchain:   Decentralized nodes hosted by oversight committee members
Security:     End-to-end encryption, multi-factor authentication (biometric + PIN)
              Regular third-party security audits
```

---

## Implementation Plan

### Phase 1: Pilot (6 months)
- Deploy in 10 high-value DPWH projects across different regions
- Distribute restricted cameras, drones, and tablets
- Train engineers and oversight committee on system usage

### Phase 2: Evaluation (3 months)
- Assess AI accuracy in detecting tampering
- Verify blockchain integrity and oversight effectiveness
- Identify improvements and lessons learned

### Phase 3: Nationwide Rollout (12 months)
- Scale to all DPWH projects (prioritize high-risk areas)
- Establish permanent oversight committee and node infrastructure

### Phase 4: Continuous Improvement
- Update AI models based on new data
- Expand oversight committee as needed
- Integrate feedback from field operations

---

## Benefits

| Benefit | Description |
|---------|-------------|
| **Transparency** | Immutable records and public dashboards ensure accountability |
| **Efficiency** | AI reduces manual oversight workload |
| **Deterrence** | Restricted equipment and blockchain prevent falsification |
| **Public Trust** | Independent oversight minimizes government interference |

---

## Challenges and Mitigations

| Challenge | Mitigation |
|-----------|-----------|
| Resistance from corrupt officials | Enforce legal mandates; involve international transparency organizations |
| High initial costs (equipment/training) | Secure funding from international grants and anti-corruption budgets |
| Technical limitations in remote areas | Provide offline-capable tablets; use satellite-based GPS for connectivity |

---

## Conclusion

BantayProyekto addresses endemic corruption in DPWH projects by combining:
- Geo-tagged media enforcement
- Advanced AI analysis
- Blockchain immutability
- Independent multi-stakeholder oversight

Successful implementation will enhance infrastructure quality, reduce costs, and restore public trust in the Philippines' public works sector.

---

## Call to Action

- **DPWH**: Adopt BantayProyekto as mandatory system for project monitoring
- **Government**: Legislate independent oversight and secure funding
- **Civil Society**: Advocate for transparency and participate in oversight
- **International Partners**: Provide technical and financial support

---

## Contact

**Author**: Joseph Arimathea  
**Email**: f16f01bdbb754b154f0b3b1fdaae9c00f36c5c0c@proton.me  
**Date**: September 2025

---

## Proof of Authorship

To verify the authorship and integrity of this whitepaper, follow these steps:

### 1. Import the Public Key

Import the author's GPG public key into your local keychain:

```bash
gpg --import allan_registos_pub.asc
```

### 2. Verify the Signature

Verify the cryptographic signature on the whitepaper PDF:

```bash
gpg --verify DPWH_Anti_Corruption_Whitepaper.pdf.asc DPWH_Anti_Corruption_Whitepaper.pdf
```

### 3. Expected Result

A successful verification will display:

```
gpg: Signature made Thu 30 Apr 2026 11:23:16 AM PST
gpg:                using RSA key DDAA1A841810340659F7F0704654D7DD338CD122
gpg: Good signature from "Allan E. Registos <allan.registos@gmail.com>" [ultimate]
```

This confirms that the document has not been tampered with and was authentically authored by Allan E. Registos.

---

## References

See the original whitepaper for complete references to academic sources, patents, and technical resources.
