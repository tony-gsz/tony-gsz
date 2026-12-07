# Hi, I'm Shize Gao. You can call me Tony.

I am a Master of Software Engineering student at the University of Melbourne. I also work part-time as a software engineer at Door Global, an AI startup in Melbourne.

I finish my degree in November 2027 and I am looking for a 2028 graduate software engineering role. I am a New Zealand citizen with full working rights in Australia.

[LinkedIn](https://www.linkedin.com/in/shizegao/) · [Email](mailto:tonygao022@gmail.com)

## About this GitHub

Most of the code I write is private. It belongs to my company or to a university team repo. So this page lists every project on my resume and says what I built. Where I can show something real, I link it.

## Work

### DOORWAYS, Door Global (Mar 2026 – now)

DOORWAYS is an invite-only AI generation web app. I built and launched it.

- It runs on Cognito, Lambda, S3 + CloudFront and on-demand SageMaker GPU endpoints. The GPU only runs when someone is using it, so the idle cost is $0.
- I built the data and ML pipeline behind it on AWS. It goes from data in S3 to data preparation, SageMaker training and serving.
- I trained and compared 5 candidate generative models with the same data, settings and seeds.
- I found that the random seed changed the scores more than the model did. So I took back the conclusions that depended on it and wrote a fixed evaluation spec.
- I fixed a production bug where the GPU auto-shutdown deleted endpoints while people were still using them.

The code is private and the app is invite-only, so there is no public demo.

### TinyDOOR, Door Global (Nov 2025 – Feb 2026)

TinyDOOR is an AI app that makes a personalised 10-page storybook for a child. I was the backend and pipeline lead in a team of 3 interns. The MVP went live.

- I rebuilt the old MVP backend as a Django service on Elastic Beanstalk with PostgreSQL and Cognito login.
- I helped design the async generation pipeline. It uses S3 events and 6 Lambda functions.
- I designed the timeout recovery. When a Lambda runs out of time, the next run reads what is already in S3 and skips the finished pages.

What I can show: [tinydoor-system-architecture](https://github.com/tony-gsz/tinydoor-system-architecture). It is a write-up of the architecture with diagrams. It has no company code.

### Smart Parking Technology, Auckland (Feb 2022 – Nov 2022)

I was a research and development intern.

- I built a React simulator that moves vehicle plates around to test the parking cameras.
- I built a Node.js decoder for the radio signals from the IoT parking sensors.

The code belongs to the company.

## Projects

### Viva, 1st place at the 2026 FEIT Hackathon (Oct 2026)

We built Viva for the Airwallex problem statement, in a team of 5. Before AI-assisted code is merged, the junior engineer explains it in a 3-minute defense. The idea is that AI can write the code but the engineer still has to understand it.

My part: I led the pitch and I built the demo web app. The demo is plain HTML, CSS and JavaScript. The backend is simulated in the browser.

What I can show: [the live demo](https://tony-gsz.github.io/viva-demo/) and [its code](https://github.com/tony-gsz/viva-demo). The team repo is [here](https://github.com/Hackathon-2026-Flying-Chinese/hackathon-2026).

### VisualEd, AI teaching image platform (Aug 2026 – Oct 2026)

VisualEd is a web app where university staff and students can find teaching images or generate new ones with AI. A subject expert checks every new image before it is shared. We built it for a University of Melbourne client in a team of 6.

My part was the AI image generation.

- I built the generation feature with FastAPI, React and PostgreSQL.
- I put the model behind one provider interface. Timeout, policy block and provider error come back as different results. Later the team added a hosted model behind the same interface.
- I tested a free local model (SD-Turbo) before the team relied on it. It was fast, about 100 ms per image on a GPU. But none of the 5 test images was usable for teaching. This showed that the expert review step is needed.

The team repo is a private university repo, so I can't link the code.

What I can show: [visualed-image-generation](https://github.com/tony-gsz/visualed-image-generation). It has screenshots of the generation page and the five images from my SD-Turbo test.

### House price from one photo (Oct 2026)

This was the final project for Computer Vision (COMP90086), in a team of two. We predict the sale price of a house from one photo of its outside.

- I fine-tuned a ResNet-50 and tuned it one change at a time.
- Then I tried frozen embeddings from 13 CLIP-style encoders. This was much better than the fine-tuned ResNet.
- The final model stacks SVRs on the best encoders. Its validation MSE is 67% lower than predicting the mean price.
- The model still predicts expensive houses far too low. I looked at why with error tables and occlusion maps.

What I can show: [house-price-from-photo](https://github.com/tony-gsz/house-price-from-photo). It has the results and the figures.

### Custom gesture control in mixed reality (2024)

This was my final year research project at the University of Auckland. We built a gesture recognition system for smart-home control with Unity (C#) and the Meta XR SDK. You record your own gestures and use them to control devices like lamps and heaters. We were a team of two. We built the recognition together, and I also built the app side: the MR interface and the mapping from gestures to devices. In our tests the custom gestures were recognised about 95% of the time.

What I can show: [mr-gesture-control](https://github.com/tony-gsz/mr-gesture-control). It has the demo video, my final report and my Unity scripts.

## Other things here

- [Regex-Pattern-Operation](https://github.com/tony-gsz/Regex-Pattern-Operation): a small Django + Next.js app. You upload a CSV, describe a pattern in plain English, and an LLM suggests the regex. There is a demo video in the repo.

## Tech I use

- **Languages:** Python, TypeScript/JavaScript, Java, C/C++
- **Frameworks and cloud:** Django, FastAPI, React, Next.js, Node.js, AWS (Elastic Beanstalk, Lambda, S3, RDS, Amplify, Cognito, EC2, CloudFront, SageMaker)
- **AI and data:** PyTorch, TensorFlow/Keras, Hugging Face, LoRA fine-tuning, model evaluation, PostgreSQL, MySQL, DynamoDB
- **Tools:** Git, Docker, Claude Code

I use AI coding tools every day. I test what they give me before I trust it.

📍 Melbourne, Australia
