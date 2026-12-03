# Information Retrieval on Crime Reports

This project extracts **Address**, **Crime**, and **Weapon** mentions from police incident narratives. The dataset was annotated with LLM assistance, and 200 reports were manually reviewed to create the gold subset.

The report compares five experiments using BERT-BiLSTM taggers, retrieval-based few-shot prompting, and Paolini-style inline markup. The best result came from **Qwen3-4B with whole-report JSON extraction**, which achieved **0.522 strict entity micro-F1** on the 189-report evaluation set.

[Read the full project report (PDF)](IR_Report.pdf)
