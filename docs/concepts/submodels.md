# Submodels

## Standard Definition (Official IDTA Specification)

> "A Submodel is a coherent, self-contained unit of information within an Asset Administration Shell that describes a specific aspect or characteristic of the asset. Submodels are modular, reusable, and can be independently exchanged, updated, or extended. Each submodel has a defined semantic structure and can be standardized as a Submodel Template for cross-industry use. Examples include submodels for identification, technical data, certificates, maintenance, or operational status."

## Simplified Definition

A Submodel is a focused section or chapter within the AAS that organizes information about one specific aspect of the asset. Just like a book has chapters (Introduction, Methods, Results, Conclusion), an AAS has submodels (Technical Data, Certificates, Maintenance Records, etc.).

Submodels are like labeled drawers in a filing cabinet or tabs in a binder:

| Filing Cabinet Analogy | AAS Submodel Equivalent |
| --- | --- |
| Drawer labeled "Employee Records" | Submodel: Personnel Information |
| Drawer labeled "Financial Documents" | Submodel: Financial Data |
| Drawer labeled "Training Certificates" | Submodel: Certifications |
| Drawer labeled "Performance Reviews" | Submodel: Performance History |

Each drawer contains only one type of document. Each submodel contains only one type of information.

### Alternative Analogy - Smartphone Apps:
Your smartphone (AAS) has different apps (Submodels):
- Contacts App = Identification Submodel
- Health App = Technical Data Submodel
- Calendar App = Maintenance Schedule Submodel
- Photos App = Documentation/Certificates Submodel

Each app does one specific job and can be updated independently.

## ⚙️ What It Does

- ✅ Organizes information into logical, focused categories
- ✅ Allows independent updates (change one submodel without affecting others)
- ✅ Enables reusability (same submodel structure can be used for different assets)
- ✅ Facilitates selective data sharing (share only relevant submodels with specific parties)
- ✅ Supports modularity (add or remove submodels as needed)
- ✅ Ensures semantic clarity (everyone knows what information is in each submodel)

## Submodel Organization Diagram

```mermaid
graph TB
    classDef startEnd fill:#DEF7EC,color:#03543F,stroke:#03543F,stroke-width:2px;
    classDef process fill:#E1EFFE,color:#1E429F,stroke:#1E429F,stroke-width:2px;

    A[AAS - Complete Digital Passport<br/>for an Asset]
    
    A --> SM1
    A --> SM2
    A --> SM3
    A --> SM4
    A --> SM5
    
    subgraph "Submodel 1: Identification"
        SM1[Identification Submodel]
        SM1D1[Unique Asset ID]
        SM1D2[Asset Name]
        SM1D3[Asset Type]
        SM1D4[Manufacturer]
        SM1D5[Serial Number]
        SM1D6[Production Date]
        
        SM1 --> SM1D1
        SM1 --> SM1D2
        SM1 --> SM1D3
        SM1 --> SM1D4
        SM1 --> SM1D5
        SM1 --> SM1D6
    end
    
    subgraph "Submodel 2: Technical Data"
        SM2[Technical Data Submodel]
        SM2D1[Dimensions]
        SM2D2[Weight]
        SM2D3[Performance Specs]
        SM2D4[Operating Limits]
        SM2D5[Material Composition]
        
        SM2 --> SM2D1
        SM2 --> SM2D2
        SM2 --> SM2D3
        SM2 --> SM2D4
        SM2 --> SM2D5
    end
    
    subgraph "Submodel 3: Certificates & Compliance"
        SM3[Certificates Submodel]
        SM3D1[Quality Certificate<br/>ISO 9001]
        SM3D2[Calibration Certificate<br/>Valid Until: 2027-03-15]
        SM3D3[Safety Certificate<br/>CE Marking]
        SM3D4[Environmental Compliance<br/>RoHS, REACH]
        SM3D5[Certificate of Analysis<br/>Purity: 99.9%]
        
        SM3 --> SM3D1
        SM3 --> SM3D2
        SM3 --> SM3D3
        SM3 --> SM3D4
        SM3 --> SM3D5
    end
    
    subgraph "Submodel 4: Maintenance History"
        SM4[Maintenance Submodel]
        SM4D1[Last Service: 2026-06-15]
        SM4D2[Next Service Due: 2026-12-15]
        SM4D3[Parts Replaced]
        SM4D4[Maintenance Provider]
        SM4D5[Service Reports]
        
        SM4 --> SM4D1
        SM4 --> SM4D2
        SM4 --> SM4D3
        SM4 --> SM4D4
        SM4 --> SM4D5
    end
    
    subgraph "Submodel 5: Real-time Status"
        SM5[Status Submodel]
        SM5D1[Current State:<br/>Operating/Idle/Maintenance]
        SM5D2[Temperature: 45°C]
        SM5D3[Pressure: 2.3 bar]
        SM5D4[Operating Hours: 1,247]
        SM5D5[Last Updated:<br/>2026-08-04 14:32:15]
        
        SM5 --> SM5D1
        SM5 --> SM5D2
        SM5 --> SM5D3
        SM5 --> SM5D4
        SM5 --> SM5D5
    end
    
    class A startEnd;
    class SM1,SM1D1,SM1D2,SM1D3,SM1D4,SM1D5,SM1D6 process;
    class SM2,SM2D1,SM2D2,SM2D3,SM2D4,SM2D5 process;
    class SM3,SM3D1,SM3D2,SM3D3,SM3D4,SM3D5 process;
    class SM4,SM4D1,SM4D2,SM4D3,SM4D4,SM4D5 process;
    class SM5,SM5D1,SM5D2,SM5D3,SM5D4,SM5D5 process;
```

## The Problem Without Submodels

### Scenario: One Big Messy File vs. Organized Submodels

```mermaid
graph TB
    classDef startEnd fill:#DEF7EC,color:#03543F,stroke:#03543F,stroke-width:2px;
    classDef process fill:#E1EFFE,color:#1E429F,stroke:#1E429F,stroke-width:2px;
    classDef alert fill:#FDE8E8,color:#9B1C1C,stroke:#9B1C1C,stroke-width:2px;

    subgraph "WITHOUT SUBMODELS - The Chaos"
        A1[Single File/Database<br/>Contains Everything Mixed]
        A1 --> A2[Technical specs mixed<br/>with certificates]
        A2 --> A3[Maintenance records<br/>scattered throughout]
        A3 --> A4[Real-time data mixed<br/>with static information]
        A4 --> A5[PROBLEMS:]
        A5 --> A6[❌ Hard to find specific info]
        A5 --> A7[❌ Updating one thing<br/>risks breaking others]
        A5 --> A8[❌ Can't share selectively]
        A5 --> A9[❌ Different formats<br/>from different sources]
        A5 --> A10[❌ No clear structure]
    end
    
    subgraph "WITH SUBMODELS - The Order"
        B1[Organized Structure<br/>Clear Separation]
        B1 --> B2[Identification<br/>Submodel]
        B1 --> B3[Technical Data<br/>Submodel]
        B1 --> B4[Certificates<br/>Submodel]
        B1 --> B5[Maintenance<br/>Submodel]
        B1 --> B6[Status<br/>Submodel]
        
        B2 --> B7[✅ Easy to find info]
        B3 --> B7
        B4 --> B7
        B5 --> B7
        B6 --> B7
        
        B7 --> B8[✅ Update independently]
        B8 --> B9[✅ Share selectively]
        B9 --> B10[✅ Standard format]
        B10 --> B11[✅ Clear structure]
    end
    
    class A1,A2,A3,A4,A5 alert;
    class A6,A7,A8,A9,A10 alert;
    class B1,B2,B3,B4,B5,B6 process;
    class B7,B8,B9,B10,B11 startEnd;
```

## Why People Are Building AAS Submodels

```mermaid
graph TB
    classDef startEnd fill:#DEF7EC,color:#03543F,stroke:#03543F,stroke-width:2px;
    classDef process fill:#E1EFFE,color:#1E429F,stroke:#1E429F,stroke-width:2px;

    A[Why Build AAS Submodels?]
    
    A --> B1[Business Needs]
    A --> B2[Technical Requirements]
    A --> B3[Regulatory Compliance]
    A --> B4[Competitive Advantage]
    
    B1 --> C1[Reduce manual work<br/>by 70-80%]
    B1 --> C2[Eliminate data entry errors]
    B1 --> C3[Faster decision making<br/>real-time data]
    B1 --> C4[Lower operational costs]
    
    B2 --> C5[System interoperability<br/>any system can connect]
    B2 --> C6[Scalability<br/>works for 1 or 10,000 assets]
    B2 --> C7[Future-proof architecture<br/>easy to extend]
    B2 --> C8[Digital transformation<br/>Industry 4.0 readiness]
    
    B3 --> C9[Automated compliance<br/>reporting]
    B3 --> C10[Complete audit trails<br/>instant verification]
    B3 --> C11[Meet ISO/IEC standards<br/>17025, 17034, 13043]
    B3 --> C12[Regulatory requirements<br/>FDA, EU MDR, etc.]
    
    B4 --> C13[Competitive differentiation<br/>modern, digital-first]
    B4 --> C14[Better customer service<br/>faster response times]
    B4 --> C15[New business models<br/>data-driven services]
    B4 --> C16[Supplier integration<br/>seamless collaboration]
    
    class A startEnd;
    class B1,B2,B3,B4 process;
    class C1,C2,C3,C4,C5,C6,C7,C8,C9,C10,C11,C12,C13,C14,C15,C16 process;
```
