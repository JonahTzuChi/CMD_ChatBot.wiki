This question came to me as I learned to develop a chat agent which lives in the command-line interface. 
I had a moment when I asked GPT to summarize our past conversation and hold the rest of the conversation with the summarized context only. But I believe that just inform GPT to set priority rather than removing the past conversation from the conversation stack. 

# Overview
`Cosine similarity` is a widely adopted way in applications like shell/command-line GPT as compared to `text-based context summarization`.
After much research on the implementation of the two, the finding below drove me to choose `text-based context summarization` over `cosine similarity` because the primary purpose of this project is to develop a chat-based agent which lives in the command-line environment. 

# cosine similarity
## Pros
* Precisely pick up the relevant context
* Less bound to noise/side-track topic

## Cons
* Require greater computation resources on the local end
* Each round of message are treated independently, thus compromising the sequential characteristic of chats
* Less intuitive to the user

# text-based context summarization
## Pros
* Can be dispatched to LLM
* Adaptive summarization, takes the entire conversation into account
* Summarization recipe can be configured in natural language

## Cons
* Cost, basically passing the entire conversations to LLM
* Depend heavily on LLM to do the job well

# Other Method
* dynamic context window (First In First Out)
* context summarization with relevance (tag each conversation with cosine similarity to the current command/request)