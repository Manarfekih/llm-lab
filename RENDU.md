# LLM Lab — Deployment Report

**Project:** Deployment and operation of a school-assistant LLM on AWS  
**Repository:** `Manarfekih/llm-lab`  
**Environment:** AWS Learner Lab, EC2, Docker Compose, Ollama, Amazon ECR, Amazon S3, GitHub Actions

## Contents

1. [Initial environment check](#1-initial-environment-check)
2. [Lab 4 — Infrastructure with CloudFormation](#2-lab-4--infrastructure-with-cloudformation)
3. [Lab 5 — CI/CD pipeline](#3-lab-5--cicd-pipeline)
4. [Lab 6 — Fine-tuning the assistant](#4-lab-6--fine-tuning-the-assistant)
5. [Lab 7 — Retrieval-Augmented Generation (RAG)](#5-lab-7--retrieval-augmented-generation-rag)
6. [Evaluation 1 — Model registry and pipeline deployment](#6-evaluation-1--model-registry-and-pipeline-deployment)
7. [Evaluation 2 — Publishing v2 and rollback](#7-evaluation-2--publishing-v2-and-rollback)
8. [Evaluation 3 — Interface customization](#8-evaluation-3--interface-customization)
9. [Bonus A — Live switching between v1 and v2](#9-bonus-a--live-switching-between-v1-and-v2)

---

## 1. Initial environment check

Before rebuilding the environment, I checked the AWS account, the CloudFormation stack, and the ECR repositories from CloudShell:

```bash
aws sts get-caller-identity --query Account --output text
aws cloudformation describe-stacks --stack-name llm-lab --query "Stacks[0].StackStatus" --output text
aws ecr describe-repositories --query "repositories[].repositoryName" --output text
```

The account identity command returned the active account. The `llm-lab` stack did not exist at that point, and no ECR repository was listed, confirming that the environment was ready to be recreated.

<img src="RENDU-assets/evidence-01.png" alt="CloudShell checks before rebuilding the environment" width="600">

*Figure 1. CloudShell checks before rebuilding the environment*

## 2. Lab 4 — Infrastructure with CloudFormation

### 2.1 Why does the template not create IAM roles?

The AWS Learner Lab provides a predefined IAM instance profile named `LabInstanceProfile`. This profile associates an existing IAM role with the EC2 instance and gives it the required AWS permissions. The lab may restrict IAM operations, so reusing the provided profile avoids the need to create a new role.

### 2.2 What does `NoEcho` hide, and what does it not hide?

`NoEcho: true` masks a parameter value in CloudFormation console displays and in certain CloudFormation API responses. However, the access code is still written to the `.env` file on the EC2 instance. `NoEcho` does not encrypt the value or protect it from someone who has sufficient permissions to access the instance and read that file.

### 2.3 Two advantages of a template over a manual installation

1. **Automation and time saving:** CloudFormation creates and configures the infrastructure automatically, instead of requiring manual creation of the EC2 instance, networking, Docker installation, and application deployment.
2. **Reproducibility and consistency:** The same template can recreate the infrastructure in another environment, reducing manual errors and configuration differences.

### 2.4 Deployment evidence

<img src="RENDU-assets/evidence-02.png" alt="CloudFormation stack output showing the application URL" width="600">

*Figure 2. CloudFormation stack output showing the application URL*

<img src="RENDU-assets/evidence-03.png" alt="The deployed assistant interface answering a question" width="600">

*Figure 3. The deployed assistant interface answering a question*

## 3. Lab 5 — CI/CD pipeline

The GitHub Actions workflow contains two main stages:

- **CI (Continuous Integration):** the `test` job runs automated tests on GitHub Actions.
- **CD (Continuous Deployment):** the `deploy` job builds the Docker image, pushes it to Amazon ECR, and deploys it on EC2.

### 3.1 Pipeline activation and failure test

The pipeline was activated and its successful execution was checked. I also introduced an intentional test failure to verify that deployment is blocked when tests fail, then corrected the issue and confirmed that the pipeline returned to green.

<img src="RENDU-assets/evidence-04.png" alt="Successful CI and deployment jobs" width="600">

*Figure 4. Successful CI and deployment jobs*

<img src="RENDU-assets/evidence-05.png" alt="GitHub Actions workflow history showing failed and successful runs" width="600">

*Figure 5. GitHub Actions workflow history showing failed and successful runs*

<img src="RENDU-assets/evidence-06.png" alt="Intentional test failure: the test job fails and deployment is skipped" width="600">

*Figure 6. Intentional test failure: the test job fails and deployment is skipped*

<img src="RENDU-assets/evidence-07.png" alt="Corrected change: the pipeline succeeds and deployment runs" width="600">

*Figure 7. Corrected change: the pipeline succeeds and deployment runs*

### 3.2 Why not store Learner Lab AWS credentials in GitHub Secrets?

Learner Lab credentials are temporary and expire. Storing them in GitHub Secrets creates a security risk. Instead, the EC2 instance uses its IAM role through `LabInstanceProfile` to access AWS without manually storing credentials.

### 3.3 What would happen without `/api/health` if the container failed to start?

The pipeline might report a successful deployment because the Docker commands completed, even though the application is not working. The health check detects this failure and marks the deployment as unsuccessful.

## 4. Lab 6 — Fine-tuning the assistant

### 4.1 Testing the original model

The original model was asked: **“What is the address of the Polytechnic School of Sousse?”** The test demonstrated that a general model could provide an incorrect or unsupported address. The assistant's response was then compared before and after specialization.

<img src="RENDU-assets/evidence-08.png" alt="Original model response to the address question" width="600">

*Figure 8. Original model response to the address question*

<img src="RENDU-assets/evidence-09.png" alt="Specialized assistant response to the address question" width="600">

*Figure 9. Specialized assistant response to the address question*

### 4.2 Evaluation results

| Model | Average recall | Answers scoring above 80% |
|---|---:|---:|
| `llama3.2:3b` | 41.8% | 0/5 |
| `eps-assistant` | 100% | 5/5 |

<img src="RENDU-assets/evidence-10.png" alt="Evaluation output comparing the base model and the fine-tuned model" width="600">

*Figure 10. Evaluation output comparing the base model and the fine-tuned model*

### 4.3 Synthesis questions

**1. Why evaluate using formulations different from those used in training?**

To check whether the model can generalize and understand new questions, rather than simply memorize training examples.

**2. Why is the fine-tuned model still around 2 GB and responding at a similar speed?**

LoRA fine-tunes only a small part of the model. The base model architecture and size remain almost unchanged, so storage requirements and inference speed are similar.

**3. Where are the model and model selection stored? What happens if CloudFormation is recreated?**

- **Model:** Stored on the EC2 instance, inside Ollama's Docker volume.
- **Model selection (`MODEL`) and system prompt:** Stored in the `.env` file on the EC2 instance.
- **ECR:** Stores the application Docker image, not the downloaded model.
- **GitHub:** Stores the source code and deployment configuration.

If the CloudFormation stack is recreated with a new EC2 instance, the locally stored model and `.env` configuration may be lost. They must be downloaded and configured again.

**4. How can fees be updated without retraining the model?**

Use Document Search (DS): store the latest official fee document and retrieve the relevant information whenever a user asks about fees. The model can then answer using the updated document without retraining.

## 5. Lab 7 — Retrieval-Augmented Generation (RAG)

### 5.1 Understanding retrieval

**What mathematical operation measures the proximity between a question and a passage?**

The application calculates cosine similarity using the dot product. Because the embeddings are normalized by `normaliser()`, the dot product measures how similar the question and each paragraph are in meaning.

**Where are the retrieved passages added to the messages sent to the model?**

In the `chat` function. The retrieved passages are added to the system prompt before the messages are sent to Ollama.

**What happens if no passage crosses the threshold?**

The configured threshold is `RAG_SEUIL = 0.45`. If no passage reaches it, the sources list remains empty. Therefore, `consigne(sources)` is not added, and the model answers using its general knowledge without retrieved documents.

<img src="RENDU-assets/evidence-11.png" alt="Cosine-similarity calculation using normalized embeddings" width="600">

*Figure 11. Cosine-similarity calculation using normalized embeddings*

<img src="RENDU-assets/evidence-12.png" alt="Retrieved passages are added to the system prompt" width="600">

*Figure 12. Retrieved passages are added to the system prompt*

### 5.2 Chat with the augmented assistant

The assistant returns answers together with a `Sources` line identifying the retrieved knowledge passages.

<img src="RENDU-assets/evidence-13.png" alt="Conversation with the RAG-enabled assistant and its source citations" width="600">

*Figure 13. Conversation with the RAG-enabled assistant and its source citations*

### 5.3 Compare RAG with fine-tuning

| Model | RAG | Average recall | Answers above 80% |
|---|---|---:|---:|
| `llama3.2:3b` | With RAG | 80.6% | 3/5 |
| `llama3.2:3b` | Without RAG | 34.5% | 0/5 |
| `eps-assistant` | With RAG | 98.9% | 5/5 |
| `eps-assistant` | Without RAG | 100% | 5/5 |

For the original model, RAG increased average recall from 34.5% to 80.6%. For the fine-tuned model, performance was already very strong without RAG (100%); adding RAG gave 98.9%, almost the same result. RAG increased response time for both models. For `llama3.2:3b`, the recorded times were 23 seconds with RAG and 16 seconds without RAG.

<img src="RENDU-assets/evidence-14.png" alt="Evaluation output for llama3.2:3b with and without RAG" width="600">

*Figure 14. Evaluation output for llama3.2:3b with and without RAG*

<img src="RENDU-assets/evidence-15.png" alt="Evaluation output for eps-assistant with and without RAG" width="600">

*Figure 15. Evaluation output for eps-assistant with and without RAG*

**Conclusion:** RAG greatly improves the original model's knowledge of the school, while fine-tuning already provides strong results on this test.

### 5.4 Update knowledge without retraining

Before updating the knowledge base, I asked: **“When is the TEF Canada session organized at the school?”** The assistant did not have the required date in its knowledge and could not provide it reliably. I then added the event information to the knowledge document and committed the change. After deployment, the assistant could retrieve and cite the new information.

<img src="RENDU-assets/evidence-16.png" alt="TEF Canada question before updating the knowledge base" width="600">

*Figure 16. TEF Canada question before updating the knowledge base*

<img src="RENDU-assets/evidence-17.png" alt="Assistant response after updating the knowledge base" width="600">

*Figure 17. Assistant response after updating the knowledge base*

### 5.5 Lab 7 summary questions

**1. Compare fine-tuning and RAG. What happens when tuition fees change? Which one allows source citations?**

- **Fine-tuning:** The model must be trained again with the updated information.
- **RAG:** Only the knowledge document and index need to be updated. No retraining is required.
- **RAG** allows source citations because the model uses retrieved document passages to answer.

**2. What is the purpose of the 0.45 threshold? What happens with 0 or 0.9?**

The `0.45` threshold filters out passages that are not sufficiently similar to the question.

- **0:** Allows irrelevant passages, adding noise.
- **0.9:** Is too strict and may reject useful passages.

**3. What happens when asking two consecutive questions? How can we improve the application?**

The second question may lack context. For example, “And for a foreign student?” may not be understood as a follow-up about tuition fees. **Improvement:** Use conversation history to rewrite the latest question into a complete question before retrieval (*query rewriting*).

**4. Why isn't the instruction enough to prevent the model from inventing an answer?**

An LLM can still hallucinate and use its general knowledge when the retrieved documents do not contain the answer. An instruction is not a guarantee. A useful improvement is to add a verification step: if no relevant passage is retrieved, the application should directly say that it does not have enough information.

## 6. Evaluation 1 — Model registry and pipeline deployment

### 6.1 Create the model registry in S3

An S3 bucket was created for model storage, and bucket versioning was enabled. The model files are stored separately from the Git repository because each model is large (approximately 1.9 GB).

<img src="RENDU-assets/evidence-18.png" alt="S3 bucket versioning enabled" width="600">

*Figure 18. S3 bucket versioning enabled*

### 6.2 Publish v1 in the registry

The fine-tuned model was uploaded to the following S3 location:

```text
s3://llm-lab-modeles-113787523813/eps-assistant/v1/model.gguf
```

The SHA-256 checksum recorded for this file was:

```text
08cf3dd18ab37ae4392fb490059ac1f1e30cf8935749f8a8d4a341b1cbf86d36
```

<img src="RENDU-assets/evidence-19.png" alt="Uploading the v1 model to the S3 registry" width="600">

*Figure 19. Uploading the v1 model to the S3 registry*

### 6.3 Deployment script and pipeline integration

The deployment script reads the model configuration, checks whether the requested model already exists in Ollama, downloads it from S3 if needed, verifies its SHA-256 checksum, imports it into Ollama, and updates the EC2 `.env` configuration. The GitHub Actions deployment pipeline runs this script as part of deployment.

<img src="RENDU-assets/evidence-20.png" alt="Pipeline log showing the model download, checksum verification, and import" width="600">

*Figure 20. Pipeline log showing the model download, checksum verification, and import*

### 6.4 Synthesis questions

**1. Why doesn't the script download the model if it already exists in Ollama? What benefit does this provide for rollback?**

The script checks whether the requested model version already exists. If it does, it skips downloading and importing it. This saves time and avoids unnecessary downloads. For rollback, an older version can be reused if it is still installed in Ollama.

**2. What happens if `MODEL_SHA256` doesn't match the downloaded file? Is `.env` modified?**

The script detects the mismatch, deletes the downloaded file, and stops deployment with an error. The `.env` file is not modified because the script exits before reaching the configuration update.

**3. Why is the model created as `eps-assistant:v1` instead of `eps-assistant`?**

Versioning allows multiple versions of the same model to coexist, such as `eps-assistant:v1` and `eps-assistant:v2`. This makes it easier to switch between versions and roll back to an older one.

### 6.5 Connect the script to the pipeline

The model deployment script was integrated into the CI/CD workflow so that the configured model is deployed as part of the normal application deployment.

<img src="RENDU-assets/evidence-21.png" alt="Assistant interface after deploying v1" width="600">

*Figure 21. Assistant interface after deploying v1*

## 7. Evaluation 2 — Publishing v2 and rollback

For this evaluation, I chose **Path B**, using the teacher-provided pre-trained model rather than training a new model in Colab.

### 7.1 Upload v2 to the S3 registry

The v2 model was uploaded to:

```text
s3://llm-lab-modeles-113787523813/mon-assistant/v2/model.gguf
```

Its SHA-256 checksum was:

```text
1c66c4ac937f76944c3869f77be4f8bb3ec16ecbe4d4655494d175ea97e9bc02
```

<img src="RENDU-assets/evidence-22.png" alt="Uploading the v2 model to the S3 registry" width="600">

*Figure 22. Uploading the v2 model to the S3 registry*

Both versions were confirmed in the registry:

```text
eps-assistant/v1/model.gguf
mon-assistant/v2/model.gguf
```

<img src="RENDU-assets/evidence-23.png" alt="S3 listing showing both v1 and v2 model files" width="600">

*Figure 23. S3 listing showing both v1 and v2 model files*

### 7.2 Deploy v2 and roll back to v1

The deployment configuration was updated to select `mon-assistant:v2`. The pipeline deployed v2 successfully. I then reran the earlier deployment to roll back to `eps-assistant:v1`. The rollback was quick because v1 was already installed in Ollama, so the script did not need to download it again.

<img src="RENDU-assets/evidence-24.png" alt="Deployment verification for the selected model version" width="600">

*Figure 24. Deployment verification for the selected model version*

<img src="RENDU-assets/evidence-25.png" alt="Application interface showing v2" width="600">

*Figure 25. Application interface showing v2*

<img src="RENDU-assets/evidence-26.png" alt="Pipeline verification after returning to v1" width="600">

*Figure 26. Pipeline verification after returning to v1*

### 7.3 Main takeaway

S3 stores the versioned model files, while `deploy/modele.env` identifies which version the pipeline should deploy. Updating that configuration and committing it triggers deployment. Keeping older model versions available makes rollback possible.

## 8. Evaluation 3 — Interface customization

### 8.1 Before customization

The original assistant interface was captured before making changes.

<img src="RENDU-assets/evidence-27.png" alt="Assistant interface before customization" width="600">

*Figure 27. Assistant interface before customization*

### 8.2 Customize the interface

The interface was personalized with the following changes:

- Changed the accent color to teal (`#0f766e`).
- Added a teal background and white text to the header.
- Added the subtitle “l'assistant de l'école”.
- Updated the message bubbles with rounded corners and subtle shadows.
- Added a welcome message.
- Changed the page title to `Assistant de Manar`.
- Changed the font to `Trebuchet MS`.

The first interface test failed because the test still expected the old title, `LLM Lab`. I updated the test to expect `Assistant de`, then the pipeline passed. The font change was also deployed successfully.

<img src="RENDU-assets/evidence-28.png" alt="Initial failed test caused by the outdated page-title expectation" width="600">

*Figure 28. Initial failed test caused by the outdated page-title expectation*

<img src="RENDU-assets/evidence-29.png" alt="Customized assistant interface after the changes" width="600">

*Figure 29. Customized assistant interface after the changes*

### 8.3 Part 9 — Synthesis questions

**1. Why is the model file not in the Git repository? What is there instead?**

The model file is very large (around 1.9 GB), so storing it in Git would make the repository heavy. Instead, Git stores the model's metadata and deployment configuration in `deploy/modele.env`, while the actual model files are stored in S3.

**2. What is the purpose of the SHA-256 hash? What would happen if someone replaced the file in S3 without changing it in `deploy/modele.env`?**

SHA-256 verifies the model's integrity. If the file is replaced, its hash will change. The deployment script will detect the mismatch, reject the file, and cancel the deployment.

**3. Why does Colab use a send URL generated by CloudShell instead of AWS credentials?**

This avoids exposing AWS credentials in Colab. The temporary URL allows Colab to upload the model to S3 without giving Colab direct access to AWS credentials.

**4. What is the purpose of bucket versioning if the S3 path already contains v1 and v2?**

The path separates logical model versions, while bucket versioning preserves previous copies of an object if it is overwritten or deleted. It provides an additional recovery mechanism.

**5. Why was the return to v1 so quick? What would need to be planned if 20 successive versions were deployed?**

The return was quick because v1 was already installed in Ollama, so it did not need to be downloaded again. With 20 versions, disk space would need to be managed and a decision made about which versions to keep locally, while storing all required versions in S3 for future rollback.

## 9. Bonus A — Live switching between v1 and v2

### 9.1 Display the model name below each answer

The backend response was updated to include the `X-Modele` header, and the frontend measurement line was updated to display its value. This makes it possible to identify which model generated each answer.

### 9.2 Create separate model profiles

Two configuration profiles were created:

- `deploy/v1.env` for `eps-assistant:v1`.
- `deploy/v2.env` for `mon-assistant:v2`.

The deployment script was modified to accept a profile path as an optional argument. Without an argument, it continues to use `deploy/modele.env`, preserving the existing CI/CD behavior.

### 9.3 Switch directly from EC2

The application was switched directly from the EC2 instance using the profile-specific deployment command, followed by `docker compose up -d --no-build`. Both versions were already present in Ollama, so the script could reuse them without downloading the model files again. The browser interface remained open and updated the active model shown in the header.

**Answer generated with v1:**

<img src="RENDU-assets/evidence-30.png" alt="Same tuition-fee question answered by eps-assistant:v1" width="600">

*Figure 30. Same tuition-fee question answered by eps-assistant:v1*

**Answer generated with v2:**

<img src="RENDU-assets/evidence-31.png" alt="Same tuition-fee question answered by mon-assistant:v2" width="600">

*Figure 31. Same tuition-fee question answered by mon-assistant:v2*

### 9.4 Direct switchover or switchover per commit?

**1. Which model was in use after the last commit, and why?**

`mon-assistant:v2` was in use because the pipeline reads `deploy/modele.env`, which still contained the v2 configuration. The direct switch to v1 did not modify this file.

**2. Why is switching via commit preferred in production?**

Switching via commit is more controlled and traceable. Every model change is recorded in Git, reviewed, tested, and deployed through the CI/CD pipeline. This reduces human errors and makes rollback easier. Direct switching is useful for quick tests, while switching via commit is safer for production.

---

## Final summary

This work covered infrastructure provisioning with CloudFormation, automated testing and deployment with GitHub Actions, fine-tuning, RAG, model versioning in S3, deployment and rollback, interface customization, and direct switching between two model versions. The deployment pipeline uses `deploy/modele.env` as the source of truth for the model version deployed after a commit, while profile-based switching from EC2 is useful for quick tests.
