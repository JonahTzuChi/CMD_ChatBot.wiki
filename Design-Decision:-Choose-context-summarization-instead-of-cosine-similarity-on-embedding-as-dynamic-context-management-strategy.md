# Overview
`Cosine similarity` is a widely adopted way in applications like shell/command-line GPT as compared to `text-based context summarization`. 
After much research around the implementation of the two, the finding below drove me to choose `text-based context summarization` over `cosine similarity`. 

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
