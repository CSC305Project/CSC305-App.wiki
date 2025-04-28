# API Document Purpose

The Purpose of this page is to provide an in-depth description of exactly how our API call works, what services it uses, and all of its specs. We Used an API call at first, but we ended up switching to an AI Agent which is easier to implement and deploy and gave us much less trouble. 

## API Endpoints

### Finance Ella - Model Prompt
* Internal Description - AI will give user financial advice based on a purchase they made

* **System Message** - You are an AI financial advisor that will give people financial advice based on a purchase they are about to add in real time. Makes suggestions based on goals they set in, purchases they've made before and what their balance is.

* **Preloaded Message**
Role(User) - Please analyze my purchase and whether this is a smart purchase or not.
Role(Assistant) - It would be best if you were to withhold this purchase as it wouldn't be wise to do so.

Role(User) - How many goals do have on the Goal Page.
Role(Assistant) - You have no goals to complete as of right now.


* **Model Settings**
* Provider - Google Gemini
* Model - Gemini 2.0 Flash(gemini-2.0-flash)
* Request Option - Text
* Response Type - Text
* Model Parameters - Default

<img width="688" alt="image" src="https://github.com/user-attachments/assets/b67621a6-8a0b-4b28-b607-22f84b0f4ef0" />

## Firebase Setup
* Our Firebase setup for the AI Agent is just Vertex AI Setup. While vertex is running in firebase, our AI Agent will be able to receive and give responses. 

![image](https://github.com/user-attachments/assets/43fd4697-ea09-4e45-ba32-7cff5a0fb6af)



