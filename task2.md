## Section 6: Supabase Object Store
Supabase is an open-source Firebase alternative that provides developers with a complete backend-as-a-service platform centered around PostgreSQL, a powerful relational database system offering full SQL capabilities, real-time subscriptions, and robust extensions for scalable data management. Its object storage is an S3-compatible service designed for storing and serving files like images, videos, and user-generated content.

Website: https://supabase.com/

**Requirements**:
- Build a document upload and file management system powered by Supabase. The backend will include API endpoints to interact with Supabse.
- **Note:** The detailed requirement will be discussed in week 4 lecture.
- Make regular commits to the repository and push the update to Github.
- Capture and paste the screenshots of your steps during development and how you test the app. Show a screenshot of the documents stored in your Supabase Object Database.

Test the app in your local development environment, then deploy the app to Vercel and ensure all functionality works as expected in the deployed environment.

**Steps with major screenshots:**

> [your steps and screenshots go here]

**1. Supabase Storage**
![Supabase Storage](picture/image-6.png)
**2. Local Tset Page**
![Local Localhost Page](picture/image-7.png)
**3. The list of files in the Documents bucket in Supabase Storage**
![Documents bucket](picture/image-8.png)
**4. Vercel Online**
![Vercel Online](picture/image-9.png)

## Section 7: AI Summary for documents
**Requirements:**  
- **Note:** The detailed requirement will be discussed in week 4 lecture.
- Make regular commits to the repository and push the update to Github.
- Capture and paste the screenshots of your steps during development and how you test the app.
- The app should be mobile-friendly and have a responsive design.
- **Important:** You should securely handlle your API keys when pushing your code to GitHub and deploying your app to the production.
- When testing your app, try to explore some tricky and edge test cases that AI may miss. AI can help generate basic test cases, but it's the human expertise to  to think of the edge and tricky test cases that AI cannot be replace. 

Test the app in your local development environment, then deploy the app to Vercel and ensure all functionality works as expected in the deployed environment. 


**Steps with major screenshots:**

> [your steps and screenshots go here]

**1. Add AI Summary Function for documents**
![AI Summary](picture/image-10.png)
**2. Show the Summary (GPT-4.1)**

2.1 Choose the GPT-4.1 Model
![GPT-4.1](picture/image-11.png)
2.2 I also add deepseekv3.2 model
![deepseek](picture/image-12.png)

**So, we can choose the models for AI Summary function.**
![Show function](picture/image-13.png)

**3. Some Tricky and Edge Tests**

3.1 Upload an empty file
![empty file](picture/image-15.png)
3.2 Retries and prompts and behaviors after a timeout when the network is slow or fails
![Timeout](picture/image-16.png)


**4. Vercel Online**

This can see the content of the AI Summary.
![AI summary content](picture/image-14.png)

## Section 8: Database Integration with Supabase  
**Requirements:**  
- Enhance the app to integrate with the Postgres database in Supabase to store the information about the documents and the AI generated summary.
- Make regular commits to the repository and push the update to Github.
- Capture and paste the screenshots of your steps during development and how you test the app.. Show a screenshot of the data stored in your Supabase Postgres Database.

Test the app in your local development environment, then deploy the app to Vercel and ensure all functionality works as expected in the deployed environment.

**Steps with major screenshots:**

> [your steps and screenshots go here]

**1. Supabase SQL Editor**
![Supabase SQL Editor](picture/image-17.png)

**2. Supabase Table Editor**
![Table Editor](picture/image-18.png)
This contains the Post-deployment testing of Vercel.


## Section 9: Additional Features [OPTIONAL]
Implement at least one additional features that you think is useful that can better differentiate your app from others. Describe the feature that you have implemented and provide a screenshot of your app with the new feature.

> [Description of your additional features with screenshot goes here]

**1. AI summarizes language selection**

When generating an AI summary, users can choose the output language: English, Chinese, or Cantonese. After selection, the AI will generate a Summary based on the chosen language (simplified Chinese, Traditional Cantonese, and Cantonese terms), and display it in the AI Summary panel on the right.
![AI summarizes language selection](picture/image-19.png)
![Show](picture/image-20.png)
**2. AI summarizes history**

Each generated summary will be written to the database (summary_history). In the AI Summary panel, you can expand "Show summary history" to view the past summary records of this file (including generation time and language), and you can expand/collapse individual records to view the full text.
![AI summarizes history](picture/image-21.png)