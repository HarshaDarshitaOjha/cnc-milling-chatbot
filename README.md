# CNC Milling Chatbot

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/16oFF8nFs49veaphhw1nq5MJ75EC2y5sN?usp=sharing)

Ask questions about historical milling experiments in Google Colab. Python retrieves experiment records and calculates results; Qwen3 helps explain them in natural language.

## 💬 Example

Ask: “Show details for case 3 run 1.”

<img width="1737" height="762" alt="image" src="https://github.com/user-attachments/assets/5e194136-be3a-426e-a00f-cf9f177181c1" />
<img width="1740" height="370" alt="image" src="https://github.com/user-attachments/assets/6c58be74-66a7-4100-8332-6540fd7053ad" />


## ⚙️ How it works

```mermaid
flowchart TD
    A(["YOUR QUESTION"]) -->|"interpreted by"| B("ROUTE THE REQUEST<br/>Python rules · Qwen for some questions")
    B -->|"selects a supported request"| C("VALIDATE & RETRIEVE<br/>Python checks the request")
    D[("MILLING DATASET<br/>mill.mat")] -->|"supplies records and signals"| C
    C -->|"retrieves matching data"| E("CALCULATE FACTS<br/>Python")
    E -->|"shows results"| F(["VERIFIED DATA<br/>Displayed directly"])
    E -->|"provides facts"| G("QWEN3<br/>Generates an explanation")
    G -->|"displays separately"| H(["MODEL EXPLANATION<br/>Check against the data"])

    classDef question fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef process fill:#e0e7ff,stroke:#6366f1,color:#1e1b4b,stroke-width:2px;
    classDef source fill:#fef3c7,stroke:#d97706,color:#451a03,stroke-width:2px;
    classDef verified fill:#ccfbf1,stroke:#0d9488,color:#042f2e,stroke-width:2px;
    classDef model fill:#f3e8ff,stroke:#9333ea,color:#3b0764,stroke-width:2px;
    class A question;
    class B,C,E process;
    class D source;
    class F verified;
    class G,H model;
    linkStyle default stroke:#94a3b8,stroke-width:2px;
```

This shows the main supported data-query path. Some requests are refused or answered directly by Python, including the last-run comparison. Documentation questions use curated README notes instead of the data lookup. Check the generated explanation against the verified data.

## 🧩 What you can explore

- Cutting conditions and recorded wear for a case or run.
- Summary statistics for a named sensor in a run.
- Supported comparisons between two runs and one specific last-run wear comparison across cases.
- Basic questions about wear and sensor fields documented in the dataset README.

## 🚀 Run in Colab

1. Open the notebook using the **Open in Colab** button above.
2. Choose a runtime and run the setup cells. The CPU model can require several GB of memory and may be slow.
3. Upload `mill.zip` when prompted by Cell 3. Download it from the [NASA Milling Wear dataset page](https://data.nasa.gov/dataset/milling-wear) if it is not included in this repository.
4. Follow the notebook instructions to load Qwen and start the conversational chat.

## 📊 Dataset

The Milling Wear dataset is published by NASA's Prognostics Center of Excellence and was provided by UC Berkeley's BEST Lab. It contains historical experimental runs, sensor signals and measured flank wear. Some wear measurements are missing.

Source: https://data.nasa.gov/dataset/milling-wear

## ⚠️ Current status and limits

This is a prototype for exploring historical records, not a live machine monitor or a wear prediction system. It handles a limited set of question formats, and its generated explanations must be checked against the displayed data.

The basic prototype has run with Qwen on a Colab GPU. The CPU model load and conversational upgrade still need an end-to-end Colab test. Update this section with actual results after testing.
