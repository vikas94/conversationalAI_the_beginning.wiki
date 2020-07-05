This wiki has all the important research I have done before building a Conversational AI agent.

I am a beginner in AI field, So anyone with basic understanding of AI, Deep learning, Machine learning can attempt to go through these links/files and can learn to build a Conversational Agent.

ConversationalAI's typical [architecture](https://towardsdatascience.com/architecture-overview-of-a-conversational-ai-chat-bot-4ef3dfefd52e) comprises of the following.
1. Speech Recognition
2. Speech To Text([STT Engine](https://nordicapis.com/5-best-speech-to-text-apis/))
3. Natural Language Understanding Component(NLU)
4. Dialogue Management system
5. Database
6. Message Generator
7. Text-To-Speech(TTS) 

![](https://miro.medium.com/max/3004/1*0JqMq7W9ndcOmL3UQ5lPhQ.png)

First we understand How the speech to text part is done. [Here](https://www.analyticsvidhya.com/blog/2019/07/learn-build-first-speech-to-text-model-python/) you can understand everything about sound-signal-processing, and you can even attempt to build your own speech to text model trained on Google's Speech command [Dataset](https://www.kaggle.com/c/tensorflow-speech-recognition-challenge).

So, I think after reading this you had a clear understanding of Speech to text, [Here](https://www.ubuntupit.com/best-open-source-speech-recognition-tools-for-linux/) you can explore the top open source software that is present for development and deployment.

Production-quality STT(Speech-to-text) is currently the domain of a handful of companies that have invested heavily in research and development of those technologies. To access proprietary STT services, newcomers need to pay in the range of one cent per utterance – a cost that becomes prohibitive for applications that scale to millions of users. To open up this area for development, Mozilla plans to open source its STT engine and models so they are freely available to the programmer community. The Mozilla open source [STT engine](https://github.com/mozilla/DeepSpeech) is designed to work on server-class machines and can scale to serve large user populations. For more information you can visit [here](https://research.mozilla.org/machine-learning/). And you can also contribute your [voice](https://voice.mozilla.org/en) for training the model.


If you are working on transcribing services go through these: [AWS](https://docs.aws.amazon.com/transcribe/latest/dg/getting-started-python.html), [Amazon Transcribe](https://aws.amazon.com/transcribe/), Sample Aws [Code](https://dev.to/botreetechnologies/voice-to-text-using-aws-transcribe-with-python-1cfc), for thorough read go through this in [STT and TTS](https://medium.com/@likhita507/conversion-of-text-to-speech-speech-to-text-using-cloud-services-5189f508bc9).

Now we focus on learning about NLU and what it does do? Here is a link to understand and compare various [NLU services](https://medium.com/@fahrettinf/natural-language-understanding-f50cc3229991) and how does [Dialogflow](https://medium.com/@samuel_22971/google-dialogflow-vs-microsoft-luis-vs-ibm-watson-assistant-conversational-ai-comparision-eb2d374f1413) come into the picture. Still so much confusion on what is NLP what is NLU and what suites you? try [this](https://chatbotsmagazine.com/these-five-platforms-will-make-your-bots-language-intelligent-634556750abd) and [this](https://monkeylearn.com/blog/natural-language-understanding/) for better understanding.

Next we come to Dialogue management system([DM](https://en.wikipedia.org/wiki/Dialog_manager)), It basically acts as a Bridge between action and input by fetching relevant data from database/web page and create a action response for the the Intents/Entities extracted by  NLU unit. So depending on the Intent of the user the DM can prescribe action like Transcribing, Information Retrieval, Asking Required details from the user.



![](https://blog.vsoftconsulting.com/hs-fs/hubfs/Dailogue%20Manager-1.jpg?width=1716&name=Dailogue%20Manager-1.jpg)



If you have already been researching about ConversationalAI you must have definitely come across Google's [Meena](https://ai.googleblog.com/2020/01/towards-conversational-agent-that-can.html) and Facebook's [Blender Bot](https://ai.facebook.com/blog/state-of-the-art-open-source-chatbot/), If you haven't, now you know :)

I have come across a wonderfully written 3 part series on Blender Bot([part-I](https://towardsdatascience.com/blender-bot-part-1-the-data-524beaedde65), [part-II](https://towardsdatascience.com/blender-bot-part-2-the-transformer-2e4d960b149f), [part-III](https://towardsdatascience.com/blender-bot-part-3-the-many-architectures-a6ebff0d75a6)). Especially [part-II](https://towardsdatascience.com/blender-bot-part-2-the-transformer-2e4d960b149f) and [part-III](https://towardsdatascience.com/blender-bot-part-3-the-many-architectures-a6ebff0d75a6) gives you good understanding of training a Message generator and how to give more human like features to the bot like Empathy, Domain Knowledge, Engaging-ness, Personality to our Bot. 

Last but definitely not the least let me introduce you to the best possible datasets online for training your model. Here you can choose the [datasets](https://lionbridge.ai/datasets/the-best-25-datasets-for-natural-language-processing/) you can use to train your Model.











 
