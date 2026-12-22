# VK Cloud AI assistant {params[number=1;position=prefix;anchor=support-ai-bot]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The AI assistant is a bot in MAX and Telegram based on artificial intelligence. It answers questions about the VK Cloud platform services, relying on the public documentation. The bot understands natural speech, and you can communicate with it as with a human.

The AI assistant works only with the public documentation and has no access to VK Cloud internal systems. For example, it cannot answer questions about the status of your requests to technical support.

## How to use the AI assistant {params[number=1.1;position=prefix;anchor=support-ai-bot-using]}

1.	Go to the AI assistant via direct links [in MAX](https://max.ru/vk_tech_support_bot) or [in Telegram](https://t.me/vk_cloud_support_bot), or find it manually by entering `@vk_cloud_support_bot` or `VK Cloud AI assistant` in the search bar.

1.	Ask the bot a question as if you were talking to a human. The more detailed you describe what interests you, the more accurate the bot's answer will be.

      The bot keeps the conversation context and saves the chat history. You can ask follow-up questions without repeating previous messages, and you can search the chat history for the information you need.

      To get the most useful and complete answer, follow these recommendations:

      * If possible, specify which VK Cloud service your question relates to. This gives the bot additional context and makes its answer more accurate.
      * The bot uses the terminology adopted in the VK Cloud public documentation. If possible, use the same terminology in your questions.

         Example: answers to questions about Arenadata DB will be more relevant than answers to questions about Greenplum. The [Arenadata DB](../../../../dbs/adb#adb-adb) service is indeed based on Greenplum, but in the documentation it is called Arenadata DB.

      * Avoid slang and abbreviations; the bot may not understand them. For example, the documentation for shared networks does not use the term "shared networks" (slang), and "legal entities" is not shortened to colloquial forms.

      <warn>

      
      To protect confidential information, do not use personal data, logins, and passwords in your questions. The AI assistant does not require such information to operate.
      

      </warn>

      <details>
      <summary>Examples of questions the bot handles well</summary>


      * How to deploy a virtual machine using terraform?
      * How to configure security groups?

      
      </details>

      <details>
      <summary>Example of a question the bot will answer inaccurately</summary>


      Consider the question: "cluster scaling". What difficulties will the bot face when answering?

      * VK Cloud has many different clusters: a Kubernetes cluster, a Spark cluster, clusters of various databases, an Arenadata DB cluster, etc. The bot does not know which cluster the user means.

         If you specify the required service in the question, the bot's answer will be more accurate. Example: "Kubernetes cluster scaling".

      * The bot does not know what exactly the user wants to learn about cluster scaling.

         If you make the question more detailed, the bot will find the most relevant information on this topic in the VK Cloud documentation. Examples of detailing:

         * How to scale a Kubernetes cluster in the management console?
         * How to configure automatic scaling of a Kubernetes cluster?
         * Which databases support cluster scaling?

      
      </details>

1. To make sure the answer is correct, check the documentation links attached to it. If all the links are irrelevant, the answer will not be complete and accurate enough. In this case, try to clarify the question: describe the problem in more detail and specify the subject area and terms.

    <details>
    <summary>Example of an irrelevant answer</summary>


    You asked about a VM or a database, but the links show that the AI assistant used only the documentation for the 1С ГРМ service or Marketplace. Most likely, these are not the sections needed to answer your question. Try to clarify the question.

    
    </details>

1. Rate the usefulness of the answer by clicking one of the suggested buttons. Your feedback will help improve the AI assistant.

If the AI assistant could not help you, contact technical support using the contact information provided in the chat.

## What the AI assistant can do {params[number=1.2;position=prefix;anchor=support-ai-bot-what-can-do]}

* Search for information in the VK Cloud documentation taking into account the context of the question. The AI assistant provides detailed answers and links to the source sections.
* Advise on problems when using VK Cloud services. For example, the bot will help you deal with errors when connecting to virtual machines.
* Explain how to build and implement solutions based on the VK Cloud platform. For example, the bot can tell you how to build a Lakehouse solution or how to make an application fault-tolerant.
* Create a technical support request right from the chat with the bot.

## How the AI assistant works {params[number=1.3;position=prefix;anchor=support-ai-bot-how-works]}

The AI assistant uses an [LLM](https://ru.wikipedia.org/wiki/Большая_языковая_модель) (Large Language Model) — a neural linguistic network trained on a large amount of data to understand and process texts in natural languages. To interact with the LLM, the AI assistant uses the [RAG](https://en.wikipedia.org/wiki/Retrieval-augmented_generation) (Retrieval Augmented Generation) method, i.e., it supplements the user's question with *context* — a set of texts obtained by searching for relevant information in the VK Cloud public documentation.

Preliminarily, the VK Cloud documentation text is split into *chunks* (articles or their parts expressing a complete thought or a chain of thoughts). Each chunk is associated with an *embedding* — an ordered set of numbers calculated by a specific algorithm. For more information about embeddings, see the [article](https://www.nkj.ru/open/36052/).

Here is what happens next:

1. The user asks the AI assistant a question.
1. The embedding of the question is calculated, and the embeddings in the VK Cloud documentation that are closest to it "in meaning" are selected.
1. The context is formed from the text of the chunks corresponding to the selected embeddings.
1. The context is combined with the user's question and passed to the LLM input.
1. The LLM returns an answer, which is displayed in the chat.

## About protection against misuse {params[number=1.4;position=prefix;anchor=support-ai-bot-protection]}

An LLM can solve a wider range of tasks than those of the AI assistant, for example, generate a marketing text or help a student with homework. To prevent misuse of the AI assistant, a multi-level protection system has been developed, which is based on an ML model (a machine learning model). A sign that the protection has been triggered is a message from the bot asking you to rephrase the question or description of the problem.

If you believe your question is correct and the protection was triggered falsely, report it to the bot administrator. This will help further train the ML model and reduce the number of false triggers.