# Intent & Slot Detection with Transformer Architectures

This project focuses on **Natural Language Understanding (NLU)** for **intent classification** and **slot filling** in both **English** and **Persian** datasets.  
The main task is to detect the **intent** of a sentence and extract **slot tags (BIO format)** for each token.  

<p align="center">
<img width="800" height="150" alt="image" src="https://github.com/user-attachments/assets/5128912e-58c9-4184-80d1-93bb55adabe9" />
<img width="800" height="145" alt="image" src="https://github.com/user-attachments/assets/8aa44e62-93a5-49f7-b9e9-a2451f665653" />
</p>

---

## 1. Encoder-only Approach (BERT-based)

We used an **encoder-only Transformer** (BERT/ParsBERT).  
- The **CLS token** embedding is used for **intent detection**.  
- The token-level hidden states are fed into a **linear classifier** for **slot filling**.  
- A **weighted cross-entropy loss** was applied to handle imbalance in BIO tags.

<p align="center">
<img width="500" height="580" alt="image" src="https://github.com/user-attachments/assets/0c1ed75d-c652-4ea3-8306-24049b3baf9a" />
</p>

We trained this model on **English** and **Persian** datasets.  
Below are the **training curves (intent accuracy, slot F1, loss, etc.) per epoch** for both languages:

<p align="center">
  <img width="620" height="658" alt="image" src="https://github.com/user-attachments/assets/08351073-f1a9-4de8-99aa-e23d1d191406" />
</p>

<p align="center">
<img width="739" height="823" alt="image" src="https://github.com/user-attachments/assets/83d9e4cf-613f-4ffe-8275-9f48ca2d5baf" />
</p>

---

## 2. Decoder-only Approach (Prompt-based)

For this part, we used **decoder-only LLMs** (Mistral, LLaMA, etc.) with **prompt engineering**:  
- A **prompt** guides the model to predict the **intent** from a predefined set.  
- Another prompt guides the model to assign **BIO tags** for slot filling.  
- We also experimented with **few-shot retrieval** to improve slot labeling.

<p align="center">
<img width="794" height="662" alt="image" src="https://github.com/user-attachments/assets/e91a5c49-bdbe-4de6-9f17-1d64f65a097b" />
</p>

The decoder models (especially **Mistral 12B Instruct**) performed better in English, while Persian results were weaker due to data/resource limitations.

---

## 3. Encoder–Decoder Approach (Full Transformer)

We also tested a **sequence-to-sequence architecture** (mT5/T5).  
- Input: full sentence tokens.  
- Output: joint representation of **intent + BIO slot sequence**.  
- Both tasks are solved **simultaneously** in a multi-task fashion.  
- Fine-tuned mT5 achieved competitive results across both languages.

---

## 4. Results & Conclusion

We compared the three approaches across **English** and **Persian** datasets:

- **Encoder-only (BERT/ParsBERT):** Stable intent accuracy and reasonable slot F1, but weaker compared to other setups.  
- **Decoder-only (LLMs):** Strong intent predictions in English, weaker slot filling in Persian.  
- **Encoder–Decoder (mT5/T5):** Best overall balance, especially for **slot filling**, due to explicit sequence generation.

Final performance comparison is illustrated below:

<p align="center">
<img width="713" height="335" alt="image" src="https://github.com/user-attachments/assets/25bd8cdc-b82f-4110-8215-2c64b4ed4218" />
<img width="692" height="325" alt="image" src="https://github.com/user-attachments/assets/877579fd-c6a9-4da4-a203-c3c05e45def1" />
<img width="754" height="347" alt="image" src="https://github.com/user-attachments/assets/64ff53ac-5620-44b4-bc2c-9605dca0b3f7" />
</p>

**Conclusion:**  
- Encoder-only is efficient and superior compared to others, but it's limited.  
- Decoder-only is promising for intent detection, but needs strong prompting for slots.  
---

