# Nguyen Anh Tan

Data Science student at the University of Science, Vietnam National University Ho Chi Minh City. I built an email agent prototype during my internship at Viettel. I am looking for an AI Engineering internship or trainee role, with a particular interest in financial applications and multilingual models.

## Selected work

| Project | Engineering question | Try it |
|---|---|---|
| [PayViet AI Copilot](https://github.com/tantdna2/payviet-ai-copilot) | Can a support agent cite the policy that applied on a given date and respect the reviewer's access level? | [Offline RAG demo](https://github.com/tantdna2/payviet-ai-copilot#run-the-retriever) · [M10 recordings](https://github.com/tantdna2/payviet-ai-copilot#payviet-ai-copilot) |
| [SafeShift](https://github.com/tantdna2/safeshift-ai) | What happens when a vision-language model overlooks a hazard and a second model disagrees? | [Run Studio on CPU](https://github.com/tantdna2/safeshift-ai#run-on-cpu) · [Review a case](https://github.com/tantdna2/safeshift-ai/blob/main/assets/case.png) |
| [Multilingual ABSA](https://github.com/tantdna2/multilingual-absa) | Can an English-trained model classify sentiment about one aspect in German, Vietnamese and Chinese? | [Compare models](https://github.com/tantdna2/multilingual-absa#reported-results) · [Inspect filtering](https://github.com/tantdna2/multilingual-absa#what-survives-preprocessing) |
| [Email Agent V1](https://github.com/tantdna2/email-agent-v1) | How do you prevent a stale approval from sending the wrong revision? | [Offline demo](https://github.com/tantdna2/email-agent-v1#offline-quick-start) · [Docker API](https://github.com/tantdna2/email-agent-v1#run-the-http-demo-with-docker) |

### What I learned

**Retrieval.** In PayViet, hybrid retrieval with reranking reached **0.725 nDCG@5** against **0.519** for BM25 on 20 core development queries. On the broader 34-query cohort, reranking improved ordering but slightly reduced recall. The public demo runs the retriever. The separate M10 recordings show an internal prototype that has not passed acceptance.

**Model evaluation.** In my SafeShift thesis I study false-safe errors in industrial inspection. The repository separates retrospective training-set analysis from the synthetic cases used to demonstrate the review interface.

**Multilingual NLP.** For our ABSA project I handled Chinese preprocessing, model training and error analysis. The team reported **71.3% mean zero-shot Macro-F1** over six language–domain pairs. The repository explains how a whitespace filter changes the Chinese evaluation population.
