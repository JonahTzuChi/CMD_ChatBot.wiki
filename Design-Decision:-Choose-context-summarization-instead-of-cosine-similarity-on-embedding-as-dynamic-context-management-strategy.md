# Overview
`Cosine similarity` is a widely adopted way in application like shell/command-line GPT as compared to text-based context summarization. 
After much research around implementation of the two, finding below had driven me to choose text-based context summarization over `cosine similarity`. 

# `cosine similarity`
## Pros
* Precisely pick up the relevant context
* Less bound to noise/side track topic

## Cons
* Require greater computation resources on local end
* Each round of message are treated independently, thus compromise the sequential characteristic of chats

