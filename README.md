# NaijaSwift Logistics – Custom Retriever

## Project Overview
This project builds a simple custom retriever that searches NaijaSwift Logistics' delivery policy and returns the most relevant information based on a customer's question.

## How It Works
- The delivery policy is divided into smaller text chunks.
- Each chunk is converted into a numerical embedding using Word2Vec.
- The embeddings are stored in a knowledge base.
- Cosine similarity compares customer questions with the stored policy chunks.
- The retriever returns the three most relevant chunks.

## Results and Reflection

The retriever handled Questions 1 and 2 well because it returned the correct delivery and damaged-item policy sections as the top results.

However, it struggled with Questions 3 and 4 because it failed to identify the jewellery restriction and cancellation policy.

For Question 5, it returned information about deliveries within Nigeria, but the policy does not confirm international delivery to Ghana.

I also noticed that most similarity scores were very high, even when the retrieved information was incorrect. This shows that a high similarity score does not always mean the correct answer has been found.

## Bonus: Minimum Similarity Score

A `min_score` option was added to the retriever to filter out results with similarity scores below a chosen threshold. This helps prevent weak matches from being returned.

## Technologies Used
- Python
- NumPy
- Gensim (Word2Vec)
- Cosine Similarity

## Conclusion
This project demonstrates how a custom retriever can search documents using embeddings and cosine similarity without using LangChain or a vector database. It also shows the importance of evaluating retrieved information instead of relying only on similarity scores.
