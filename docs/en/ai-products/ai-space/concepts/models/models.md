# Models {params[number=1;position=prefix;anchor=ai-space-concepts-models]}

A model in VK AI Space is a machine learning algorithm available in a project for processing requests. Models can hold conversations, process documents, search for answers in a knowledge base, and work with images.

Models run on the VK AI Space side. Users test models in the service interface and connect them to their applications through the API.

The set of models is the same for the entire [organization](../organization#ai-space-concepts-organization). The same models are available in all projects at the same price.

## Model types {params[number=1.1;position=prefix;anchor=ai-space-concepts-models-types]}

The model type determines which tasks it is suited for. VK AI Space offers:

- Text models — generate and analyze text: they hold conversations, answer questions, and follow instructions.
- Multimodal models — analyze not only text but also images and videos: they recognize text in scans, describe photos, and answer questions about screenshots. A multimodal model returns the analysis results as text.

## Additional model capabilities {params[number=1.2;position=prefix;anchor=ai-space-concepts-models-capabilities]}

Models of the same type can support different additional capabilities. Unlike [characteristics](#ai-space-concepts-models-card), a capability cannot be measured. A model either supports it or does not.

VK AI Space offers models with the following capabilities:

- Function calling — the model generates a call to an external function according to a given schema. This allows you to connect your own tools and APIs to the model.
- Structured output — the model returns a response strictly following a given JSON schema. This is useful for integrations and automatic response processing.
- Reasoning — the model analyzes the task before answering and identifies intermediate steps. Such models handle calculations and complex questions better, but usually take longer to respond and consume more tokens.

## Model characteristics {params[number=1.3;position=prefix;anchor=ai-space-concepts-models-card]}

To choose a model for your task, compare its characteristics:

- Context size — the number of tokens the model can hold in a single request. A *token* is a unit of text for the model: a word, part of a word, or a punctuation mark. The cost is calculated based on tokens, and the length of the request and response is measured in tokens.

  The context includes the system prompt, the conversation history, the documents provided, and the model's response. The model does not process a request that does not fit in the context. In this case, shorten the conversation history or the amount of documents.

- Maximum number of output tokens — the number of tokens the model can generate in a single response.

- Quantization — the format for storing the model weights. Examples: FP8, BF16, or INT4. The lower the bit depth, the faster and cheaper the model, but the quality of responses may also be lower.

- Benchmarks — the results of the model passing open tests. Benchmarks allow you to evaluate models by the following indicators:

  - Intelligence — the model's reasoning ability. The average result in the GPQA Diamond (scientific questions) and AIME (Olympiad mathematics) tests is used for evaluation.
  - Code — the model's ability to write code and work with tools in real projects. The average result in the LiveCodeBench and SWE-bench Verified tests is used for evaluation.
  - Knowledge — the model's knowledge in various fields and its ability to solve tasks in Russian. The average result in the MMLU-Pro and MERA tests is used for evaluation.

  Benchmarks help you compare models with each other, but they do not replace testing on your data. Before connecting a model to an application, [compare](../../instructions/models/comparison#ai-space-instructions-models-comparison) several models on typical requests.

- Price — the cost of 1 million input, output, and cached tokens.

## Generation parameters {params[number=1.4;position=prefix;anchor=ai-space-concepts-models-parameters]}

Generation parameters affect what the model's response will be:

- Temperature (`temperature`) — the degree of randomness of the responses. Low values produce accurate and predictable responses, while high values produce creative and diverse ones.
- Output tokens (`max_completion_tokens`) — the maximum number of tokens in the response. The value cannot exceed the model's maximum number of output tokens.
- Top-p (`top_p`) — selecting the next words by cumulative probability. The lower the value, the more accurate and predictable the response.
- Top-k (`top_k`) — restricting the choice of the next word to the most likely options. The lower the value, the more predictable the text.

Models may not support some of these parameters.

Define the task and the behavior rules for the model using a system prompt — an instruction that is passed along with each request.

## Request to the model {params[number=1.5;position=prefix;anchor=ai-space-concepts-models-request]}

The VK AI Space API is compatible with the OpenAI API. You can use the OpenAI SDK and HTTP clients for requests. The base URL is the same for all models. To select a model, specify it in the `model` parameter.

The request is executed with an [API key](../api-keys#ai-space-concepts-api-keys):

- A personal key acts on behalf of its creator and with the creator's permissions in all projects the creator is a member of.
- A [virtual user](../organization#ai-space-concepts-organization-users) key acts with the permissions and spending limits of the virtual user within the virtual user's project.

In an API request, the response type is set by the `stream` parameter. The model's response can be:

- regular (`stream: false`) — delivered in full as a single message;
- streaming (`stream: true`) — delivered to the client in parts as it is generated.

If any of the applicable [spending limits](../billing#ai-space-concepts-balance-control) is exhausted, the request will be rejected.

## Cost {params[number=1.6;position=prefix;anchor=ai-space-concepts-models-cost]}

Each model has its own price. The price is specified per 1 million tokens and differs for the following types of tokens:

- Input tokens — the tokens of the request: the system prompt, conversation history, documents, and question.
- Output tokens — the tokens of the model's response.
- Cached tokens — the tokens of the request that the model has already processed before. For example, the tokens of a repeated system prompt or conversation history can be cached. If the model does not support caching, such tokens are not billed separately.

Some models are available free of charge.

The cost of a request is calculated based on the model price and the actual number of tokens and is deducted from the [organization's billing account](../billing#ai-space-concepts-billing). A request that the model returned an error for is not billed. If a streaming response is interrupted, the cost of the actually received part of the response is deducted.
