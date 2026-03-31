# Clifford Family Tree — Visual Diagram

**Last Updated:** 2026-03-31

---

## How to View This Diagram

This document contains Mermaid diagrams. View them using:
- [Mermaid Live Editor](https://mermaid.live) — Copy/paste the code
- VS Code — Install "Mermaid Preview" extension
- GitHub/GitLab — Native rendering
- Obsidian, Notion, or similar apps

---

## Immediate Family

```mermaid
graph TD
    CG["Clifford Gomez"] --- GH["Gertrude Henry<br/>(née Virge)"]
    GH --- AC["Anil Clifford"]
    GH --- AJC["Ajith Clifford"]
    GH --- JAC["John (Archie) Clifford"]

    AC --- RA["Radhika Ananthan"]
    AC --- AE["Anika Eden Clifford"]

    AJC --- V["Vincy"]
    AJC --- TC["Tony Clifford"]
    AJC --- EC["Evan Clifford"]
    AJC --- JC["Julia Clifford"]

    JAC --- B["Babitha"]
    JAC --- ETC["Ethan Clifford"]

    style AC fill:#e1f5ff
    style AJC fill:#e1f5ff
    style JAC fill:#e1f5ff
    style AE fill:#fff4e1
    style TC fill:#fff4e1
    style EC fill:#fff4e1
    style JC fill:#fff4e1
    style ETC fill:#fff4e1
```

---

## Full Maternal Family Tree

```mermaid
graph TD
    %% PORTUGUESE ANCESTRY
    PGF["Portuguese<br/>Great-Great-Grandfather"] === MF1["Mary Rozario's Father"]
    PGF --- B1["Mary Rozario's Father's Older Brother"]

    %% ROZARIO LINE - MARY'S FAMILY
    MF1 === MR["Mary Rozario"]
    MR === JKR["John (Kutty) Rozario"]

    %% LAWRENCE BRANCH
    B1 --- LR["Lawrence Rozario"]
    LR === LW["Lawrence's Wife"]
    LW --- BRL["Lawrence's Wife's Brother"]

    %% DUGGIE & DANNY - BLOOD RELATIVES
    BRL --- GD1["[Child]"]
    GD1 --- DND["Duggie & Danny<br/>(Brothers)"]

    %% LAWRENCE'S CHILDREN
    LR === LW
    LR --- FR["Fr. Richard"]
    LR --- Frank["Frank"]
    LR --- Robert["Robert"]
    LR --- Peter["Peter"]
    LR --- JR["John Rozario"]
    LR --- ED["Edward Rozario"]

    %% JOHN (KUTTY) & MARY'S CHILDREN
    JKR === MR
    MR --- ACY["Allen Cy Virge"]
    MR --- HV["Henry Virge"]

    %% EDWARD'S LINE
    ED === Julie["Julie"]
    ED --- Hubert["Hubert Rozario"]
    ED --- Llolly["Llolly"]
    ED --- Meryl["Meryl"]
    ED --- Shirley["Shirley"]

    %% HUBERT'S FAMILY
    Hubert === Pearly1["Pearly<br/>(Hubert's wife)"]
    Hubert --- Ryan["Ryan Rozario"]
    Hubert --- Carol["Carol Rozario"]
    Hubert --- Julian["Julian Rozario"]

    %% PEARLY'S FAMILY
    Pearly1 --- Norma["Norma<br/>(Pearly's sister)"]
    Norma === Duggie["Duggie"]

    %% JOHN ROZARIO'S CHILDREN
    JR --- JW["John's Wife"]
    JR --- Hilda["Hilda"]
    JR --- FAJ["Fr. A J Rozario"]
    JR --- Edgar["Edgar Rozario"]
    JR --- Stanley["Stanley Rozario"]
    JR --- Myrtle["Myrtle Rozario"]

    %% EDGAR'S FAMILY
    Edgar === Yvonne["Yvonne"]
    Edgar --- Marie["Marie Rozario"]
    Edgar --- Calcino["Calcino Rozario"]
    Edgar --- Vincent["Vincent Rozario"]
    Edgar --- Pearly2["Pearly Rozario<br/>(Edgar's daughter)"]
    Edgar --- Jean["Jean Rozario"]
    Edgar --- Audrey["Audrey Rozario"]

    %% MARRIAGE CONNECTIONS
    Marie === Danny["Danny"]
    DND --- Duggie

    %% FERNANDEZ LINE
    NF["Norbert Fernandez"] === JF["Joanna Fernandez"]
    NF --- NFB["Norbert's Brother"]

    NF --- MaryF["Mary Fernandez"]
    NF --- Victoria["Victoria"]
    NF --- Marymma["Marymma"]
    NF --- GStep["Gertrude<br/>(step-sister)"]

    %% NORBERT'S BROTHER'S LINE
    NFB --- NBChild["[Child]"]
    NBChild --- Alex["Alex"]
    Alex --- Suma["Suma"]

    %% HENRY & MARY - YOUR GRANDPARENTS
    HV === MaryF["Mary Fernandez<br/>(became Mary Virge)"]
    HV --- GH["Gertrude Henry"]

    %% YOUR IMMEDIATE FAMILY
    GH === CG["Clifford Gomez"]
    GH --- AC2["Anil Clifford"]
    GH === CG

    AC2 === RA2["Radhika Ananthan"]
    AC2 --- AE2["Anika Eden Clifford"]

    GH --- AJC2["Ajith Clifford"]
    GH --- JAC2["John (Archie) Clifford"]

    AJC2 === V2["Vincy"]
    AJC2 --- TC2["Tony Clifford"]
    AJC2 --- EC2["Evan Clifford"]
    AJC2 --- JC2["Julia Clifford"]

    JAC2 === B2["Babitha"]
    JAC2 --- ETC2["Ethan Clifford"]

    %% STYLING
    style AC2 fill:#e1f5ff
    style AJC2 fill:#e1f5ff
    style JAC2 fill:#e1f5ff
    style AE2 fill:#fff4e1
    style TC2 fill:#fff4e1
    style EC2 fill:#fff4e1
    style JC2 fill:#fff4e1
    style ETC2 fill:#fff4e1
    style GH fill:#ffe1f5
    style HV fill:#ffe1f5
    style MaryF fill:#ffe1f5
    style MR fill:#e1ffe1
    style JKR fill:#e1ffe1
```

---

## Simplified View — Your Lineage

```mermaid
graph TD
    YOU["Anil Clifford"] === RA["Radhika Ananthan"]
    YOU --- AE["Anika Eden Clifford"]

    YOU --- GH["Gertrude Henry"] === CG["Clifford Gomez"]

    GH --- HV["Henry Virge"] === MF["Mary Fernandez"]

    HV --- JKR["John (Kutty) Rozario"] === MR["Mary Rozario"]
    HV --- JV["John (Kutty) Virge?"] === MV["Mary Virge?"]

    MF --- NF["Norbert Fernandez"] === JF["Joanna Fernandez"]

    MR --- MRF["Mary's Father"] === MRM["Mary's Mother"]
    MRF --- PGF["Portuguese Great-Great-Grandfather"]

    style YOU fill:#e1f5ff
    style AE fill:#fff4e1
    style GH fill:#ffe1f5
    style HV fill:#ffe1f5
    style MF fill:#ffe1f5
    style PGF fill:#ffe1e1
```

---

## Marriage Connections Diagram

```mermaid
graph LR
    subgraph ROZARIO_FAMILY["Rozario Family"]
        LR["Lawrence Rozario"]
        JR["John Rozario"]
        ER["Edward Rozario"]
        EdgarR["Edgar Rozario"]
    end

    subgraph EXTENDED["Extended Family"]
        LW_B["Lawrence's Wife's Brother"]
        PearlyS["Pearly's Sister Norma"]
    end

    subgraph INLAWS["In-Laws by Marriage"]
        Duggie["Duggie"]
        Danny["Danny"]
        PearlyH["Pearly (Hubert's Wife)"]
        MarieR["Marie Rozario"]
    end

    LR --> JR
    JR --> ER
    JR --> EdgarR

    LW_B -.->|grandchildren| Duggie
    LW_B -.->|grandchildren| Danny

    Duggie --> PearlyS
    Danny --> MarieR

    ER --> Hubert["Hubert"]
    Hubert --> PearlyH

    EdgarR --> MarieR

    PearlyH -.->|sister| PearlyS

    style Duggie fill:#ffe1e1
    style Danny fill:#ffe1e1
    style PearlyH fill:#e1f5ff
    style MarieR fill:#e1f5ff
```

---

## Legend

| Color | Meaning |
|-------|---------|
| 🔵 Blue | You and your brothers |
| 🟡 Yellow | Your generation (children) |
| 🩷 Pink | Grandparents |
| 🟢 Green | Rozario lineage |
| 🔴 Red | In-laws / Connected by marriage |

---

## Notes

- **Two Pearlys**: Edgar's daughter (Pearly Rozario) is different from Hubert's wife (Pearly)
- **Duggie & Danny**: Blood relatives through Lawrence Rozario's wife's brother; also connected by marriage to the Rozario family
- **Portuguese ancestry**: Flows through Mary Rozario's grandfather
