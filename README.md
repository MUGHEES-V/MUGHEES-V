I'm a machine learning engineer in Lahore, Pakistan. I work on production computer vision: segmentation, keypoints and depth, and the services around them.

I quote numbers with the test set they came from, and I say what I have not tested.

### Here

- [defect-detection](https://github.com/MUGHEES-V/defect-detection): a casting defect classifier, from notebook to ONNX to a tested FastAPI service. On 195 test images it missed 0 of 117 defective parts, with 2 false positives.
- [local-rag-agent](https://github.com/MUGHEES-V/local-rag-agent): a question-answering service that runs on one machine. A router chooses between a direct answer, a knowledge base and web search. It routed 29 of 30 held-out questions correctly. One of its six pass marks failed, and the README shows why.
- [outreach-pipeline](https://github.com/MUGHEES-V/outreach-pipeline): ten small Python services over one SQLite database. The tests kill the run at every outside call and check that no email is sent twice.
- [obd2-esp32-reader](https://github.com/MUGHEES-V/obd2-esp32-reader): ESP32 firmware that reads engine data through an OBD-II adapter. The logic is tested on a PC against a simulated adapter. It has not run on hardware yet.

### What I have not done

I have not trained a foundation model or run a service at very high request volume. Most of my results come from internal test sets.

[mugheesulhaq.online](https://mugheesulhaq.online) · [LinkedIn](https://www.linkedin.com/in/mughees-ml-engineer)
