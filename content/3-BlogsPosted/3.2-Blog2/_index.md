---
title: "Blog 2"
date: 2026-12-16
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# BUILDING A CONTEXTUAL CHATBOT WITH AMAZON BEDROCK KNOWLEDGE BASES

**Author:** Hien Van (Văn Phú Hiền)  
**Post link:** [https://web.facebook.com/groups/awsstudygroupfcj/posts/2370335717064720](https://web.facebook.com/groups/awsstudygroupfcj/posts/2370335717064720)

---

A chatbot that only answers basic questions has quite limited value. To be truly useful, a chatbot needs to answer based on an enterprise's internal data. In this post, I will summarize and share a solution for building a chatbot using Amazon Bedrock Knowledge Bases.

## 1. RAG AND THE CHALLENGES OF BUILDING IT YOURSELF

Retrieval Augmented Generation (RAG) combines an LLM with an information retrieval step from a private data store, helping answers stay grounded in real data and reducing "hallucination." RAG consists of two flows:

- Data ingestion: documents are split into chunks, converted into embeddings, and stored in a vector database.
- Answer generation: the user's question is converted into an embedding, the most similar chunks are retrieved, and they are combined into a prompt for the LLM to answer.

Building RAG from scratch requires managing many components (vector database, retrieval, prompts, models) and manually choosing chunk sizes, generating embeddings, etc. This preparation can take weeks.

## 2. AMAZON BEDROCK KNOWLEDGE BASES

This is a serverless, fully managed service:

- The StartIngestionJob API automatically splits documents into chunks, generates embeddings, and writes them to a vector index.
- The RetrieveAndGenerate API retrieves relevant chunks and invokes the LLM to generate an answer.
- Every retrieved piece of information includes source citations.
- Supports short-term conversational memory via sessionId.

## 3. SOLUTION ARCHITECTURE

Data ingestion flow:

1. Upload documents to Amazon S3.
2. S3 triggers AWS Lambda to sync with the knowledge base.
3. Lambda calls StartIngestionJob. Documents are chunked, converted into embeddings using Amazon Titan, and stored in Amazon OpenSearch Serverless.

Q&A flow:

1. The user enters a question in the React UI.
2. The request goes through Amazon API Gateway to Lambda, which calls RetrieveAndGenerate.
3. The question is converted into a vector, similar chunks are retrieved, combined into the prompt, and sent to the LLM.
4. The answer and citations are displayed to the user.

![RAG chatbot architecture with Amazon Bedrock Knowledge Bases](/images/3-BlogsPosted/3.2-Blog2/kien-truc-bedrock-knowledge-bases.png)

*Figure 1. RAG chatbot architecture with Amazon Bedrock Knowledge Bases*

## 4. DEPLOYMENT

- Enable model access for Titan Embeddings G1 - Text and Claude Instant 1.2 in Bedrock.
- Install AWS CLI, AWS CDK, Node.js 20.x, and Docker.
- Clone the aws-samples/amazon-bedrock-rag repo, navigate to the backend folder, run npm install, then cdk deploy --context allowedip="x.x.x.x/32". Note down the two outputs: APIGatewayUrl and DocsBucketName.
- Upload Amazon's shareholder letters to the DocsBucketName bucket.
- Navigate to the frontend folder, run npm install and npm run start, enter the API Gateway URL, and start asking questions.

![cdk deploy command output (APIGatewayUrl, DocsBucketName)](/images/3-BlogsPosted/3.2-Blog2/ket-qua-cdk-deploy.jpg)

*Figure 2. cdk deploy command output (APIGatewayUrl, DocsBucketName)*

## 5. RESULTS

For example, when asked "What is AWS year-over-year revenue in 2022?", the chatbot answers that AWS revenue grew 29%. Thanks to sessionId, the chatbot also understands follow-up questions like "and, 2021?" without needing to repeat the context.

Note: run cdk destroy to delete resources after testing to avoid incurring costs.

![Chatbot UI displaying answers with source citations](/images/3-BlogsPosted/3.2-Blog2/giao-dien-chatbot-tra-loi-kem-trich-dan.jpg)

*Figure 3. Chatbot UI displaying answers with source citations*

## 6. CONCLUSION

Amazon Bedrock Knowledge Bases makes it easy to build a serverless RAG system without having to handle chunking, embeddings, or retrieval infrastructure yourself, allowing the development team to focus on business logic and user experience.

## REFERENCES

- AWS: Build a contextual chatbot application using Amazon Bedrock Knowledge Bases
<https://aws.amazon.com/blogs/machine-learning/build-a-contextual-chatbot-application-using-knowledge-bases-for-amazon-bedrock/>
- AWS: Amazon Bedrock Knowledge Bases
<https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html>
- GitHub: aws-samples/amazon-bedrock-rag
<https://github.com/aws-samples/amazon-bedrock-rag>
